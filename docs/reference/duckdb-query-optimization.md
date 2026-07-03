# STAC Item 스키마를 위한 DuckDB 쿼리 최적화 검토

## 목적

이 문서는 [ADR 0002](../adr/0002-use-variant-for-stac-metadata.md)를 `core physical column + residual VARIANT` 방향을 검토하기 위한 참고 자료다. 결론을 미리 정하지 않고, DuckDB optimizer와 실행 엔진 관점에서 어떤 필드를 physical column으로 둘 때 실질적 이점이 생기는지 확인한다.

DuckDB 문서는 버전별로 동작이 바뀔 수 있다. 아래 내용은 작성 시점의 DuckDB current 문서를 기준으로 하며, 프로젝트가 특정 DuckDB 버전을 target으로 삼으면 다시 확인해야 한다.

## 확인한 사실

### Predicate pushdown과 filter pushdown

- 사실: DuckDB optimizer는 filter를 해당 column이 처음 등장하는 operator까지 pushdown한다. equality predicate를 통해 filter를 복제해 반대편 scan도 줄일 수 있다. 출처: https://duckdb.org/2024/11/14/optimizers
- 사실: DuckDB는 일반적인 typed column에 대해 자동 zonemap, 즉 min-max index를 만든다. scan 단계에서 min/max 범위가 predicate와 맞지 않으면 row group을 skip할 수 있다. 출처: https://duckdb.org/docs/current/guides/performance/indexing
- 사실: ART index scan은 equality와 `IN (...)` predicate에서 고려된다. DuckDB 문서는 expression index가 index scan 대상으로 쓰이지 않는다고 설명한다. 출처: https://duckdb.org/docs/current/guides/performance/indexing
- 사실: DuckDB는 여러 filter 중 저렴한 filter를 비싼 expression filter보다 먼저 실행하도록 재배열할 수 있다. 출처: https://duckdb.org/2024/11/14/optimizers

해석: `datetime >= ...`, `collection = ...`, `cloud_cover < ...` 같은 typed physical column predicate는 scan-level pushdown, zonemap pruning, 통계 기반 planning에 가장 직접적으로 노출된다. 같은 조건이 `VARIANT`/`JSON` path extraction과 cast로 표현되면 동일한 수준의 최적화를 받는다고 가정하면 안 된다.

더 확인할 점: DuckDB가 `VARIANT` 내부 path에 대해 native table에서 path-level min/max 통계를 만들거나 scan-level filter를 생성하는지 실제 `EXPLAIN`으로 확인해야 한다.

### Column statistics와 zone map

- 사실: DuckDB zonemap은 일반 typed column에 자동 생성된다. 문서는 정렬된 `DATETIME` column을 zonemap이 특히 잘 작동하는 예로 든다. 출처: https://duckdb.org/docs/current/guides/performance/indexing
- 사실: `SUMMARIZE`는 column별 min, max, approximate uniqueness, null percentage 등을 계산할 수 있다. 출처: https://duckdb.org/docs/current/guides/meta/summarize
- 사실: DuckDB optimizer는 join의 equality 조건과 column min/max 통계를 이용해 새 filter를 합성할 수 있다. 출처: https://duckdb.org/2024/11/14/optimizers

해석: physical column은 DuckDB가 column 단위 통계를 갖는 가장 명확한 형태다. 반대로 하나의 residual `content VARIANT` column은 그 자체로는 column이지만, `properties.eo:cloud_cover` 같은 내부 path가 별도 typed column처럼 통계에 노출된다고 볼 수 없다.

더 확인할 점: residual `VARIANT` path에 대한 statistics propagation 여부, selectivity estimation 품질, join order 영향은 benchmark와 query plan으로 확인해야 한다.

### Projection pruning과 materialization

- 사실: DuckDB는 vectorized columnar execution engine을 사용한다. 출처: https://duckdb.org/why_duckdb, https://duckdb.org/docs/current/internals/vector
- 사실: `EXPLAIN`은 scan operator가 plan에 필요한 column만 읽는 형태를 보여준다. 출처: https://duckdb.org/docs/current/guides/meta/explain
- 사실: Parquet scan에서는 projection pushdown을 통해 필요한 column만 읽을 수 있다. 출처: https://duckdb.org/docs/current/data/parquet/overview

해석: 쿼리가 `id`, `collection`, `datetime` 같은 physical column만 사용하면 큰 residual column을 읽지 않아도 된다. 반면 residual 내부 path 하나를 참조하면 최소한 residual column 또는 외부 포맷의 해당 path 표현을 읽고 해석해야 한다.

더 확인할 점: selective physical filter가 먼저 적용된 뒤 residual `VARIANT` extraction이 late materialization되는지, 모든 native table plan에서 보장되는지는 확인되지 않았다.

### JSON/VARIANT extraction 비용

- 사실: DuckDB JSON 함수는 `json_extract`, `json_extract_string`, `->`, `->>` 등을 지원한다. 출처: https://duckdb.org/docs/current/data/json/json_functions
- 사실: DuckDB 문서는 여러 JSON path를 개별 extraction하면 같은 JSON을 여러 번 parse할 수 있으므로 path list extraction을 권장한다. 출처: https://duckdb.org/docs/current/data/json/json_functions
- 사실: DuckDB `VARIANT`는 value별 type information을 가진 typed binary representation이다. DuckDB 문서는 JSON text보다 압축과 query performance가 낫다고 설명한다. 출처: https://duckdb.org/docs/current/sql/data_types/variant
- 사실: `VARIANT` field는 dot notation 또는 `variant_extract`로 접근할 수 있다. 출처: https://duckdb.org/docs/current/sql/data_types/variant

해석: `VARIANT`는 JSON보다 나은 residual 후보지만, physical typed column과 동등하다는 뜻은 아니다. 자주 filter/join/group/order에 쓰이는 path라면 extraction과 cast 비용을 실제 비용으로 취급해야 한다.

### Join, order, group에서 physical key와 extracted expression의 차이

- 사실: DuckDB join order optimizer는 join predicate와 table statistics를 이용해 intermediate tuple 수를 줄인다. 출처: https://duckdb.org/2024/11/14/optimizers
- 사실: DuckDB는 hash join build side의 min/max key를 probe side scan filter로 pushdown할 수 있다. 출처: https://duckdb.org/2024/11/14/optimizers
- 사실: DuckDB 문서는 ART index가 join, aggregation, sorting 성능에는 영향을 주지 않는다고 설명한다. 출처: https://duckdb.org/docs/current/guides/performance/indexing

해석: join key나 grouping key가 physical typed column이면 통계, dynamic filter, clean equality predicate를 활용하기 쉽다. `variant_extract(...)` 결과로 join/group/order를 수행할 수도 있지만 extraction 값 생성과 selectivity estimation 문제가 남는다.

더 확인할 점: 같은 residual path가 `WHERE`, `SELECT`, `JOIN`, `GROUP BY`, `ORDER BY`에 반복 등장할 때 DuckDB가 expression을 재사용하는지 확인해야 한다.

### Temporal/spatial predicate

- 사실: DuckDB 문서는 ordered `DATETIME` column이 zonemap 효율을 크게 높일 수 있다고 설명한다. 출처: https://duckdb.org/docs/current/guides/performance/indexing
- 사실: DuckDB spatial extension은 `GEOMETRY`에 R-tree index를 제공한다. R-tree는 minimum bounding rectangle을 이용해 candidate row를 줄이고, 이후 exact spatial predicate를 평가한다. 출처: https://duckdb.org/docs/current/core_extensions/spatial/r-tree_indexes
- 사실: R-tree는 `GEOMETRY`에만 적용되며, `ST_Intersects`, `ST_Within`, `ST_Contains` 등 문서화된 predicate shape에서 사용된다. 한쪽 argument는 planning-time constant여야 한다. 출처: https://duckdb.org/docs/current/core_extensions/spatial/r-tree_indexes

해석: STAC temporal predicate는 typed timestamp/range column으로 표현할 때 optimizer-visible range predicate가 된다. STAC spatial predicate는 `GEOMETRY` physical column과 numeric bbox prefilter가 서로 다른 최적화 표면을 제공한다. residual 안의 geometry/bbox는 R-tree나 scalar zonemap 이점을 받는다고 볼 수 없다.

### 외부 포맷과 native table의 차이

- 사실: DuckDB Parquet scan은 projection pushdown과 filter pushdown을 지원한다. 출처: https://duckdb.org/docs/current/data/parquet/overview
- 사실: DuckDB `VARIANT` 문서는 Parquet shredding을 통해 variant data를 typed column으로 분해할 수 있고, 이를 통해 predicate pushdown과 efficient column access가 가능할 수 있다고 설명한다. 출처: https://duckdb.org/docs/current/sql/data_types/variant

해석: Parquet + shredded VARIANT에서 가능한 최적화를 DuckDB native table이나 일반 residual VARIANT에 그대로 옮겨서는 안 된다. ADR은 storage profile별로 주장을 분리해야 한다.

## ADR 0002에서 봐야 할 점

- physical typed column은 DuckDB의 documented filter pushdown, zonemap skipping, per-column statistics, join/order/group key 처리에 가장 명확하게 연결된다.
- residual `VARIANT`는 JSON보다 나은 semi-structured representation일 수 있지만, hot predicate나 join key를 숨겨도 된다는 근거는 아니다.
- physical column 여부는 STAC core 여부만으로 결정하면 안 된다. query workload, selectivity, ordering, partitioning, grouping, export/hydration 필요성을 함께 봐야 한다.
- ADR 0002는 `VARIANT` path query가 physical column과 같은 방식으로 최적화된다고 쓰면 안 된다.
- `VARIANT` shredding은 Parquet/lakehouse profile에서는 중요한 중간 선택지지만, native DuckDB table의 logical storage model을 대체하지 않는다.

## 남은 질문

1. representative STAC query에서 residual `VARIANT` path predicate가 scan filter로 내려가는가, 아니면 post-scan expression filter인가?
2. native DuckDB table에서 `VARIANT` path별 min/max/null statistics가 생성/사용되는가?
3. physical `datetime` filter와 residual에서 추출/cast한 datetime filter의 차이는 ordered/unordered data에서 얼마나 큰가?
4. bbox scalar column, `GEOMETRY` + R-tree, residual geometry extraction 중 어떤 방식이 STAC spatial query에 유리한가?
5. 같은 residual path를 여러 query clause에서 쓸 때 extraction이 반복되는가?
6. generated/materialized column이나 view가 base schema widening보다 나은 promotion mechanism이 될 수 있는가?
7. native DuckDB, Parquet, shredded VARIANT, GeoParquet에서 같은 schema 결정이 유지되는가?

## ADR 0002가 근거 없이 가정하면 안 되는 것

- JSON/VARIANT path predicate가 physical column predicate와 같은 scan-level pruning을 받는다는 가정
- `VARIANT`가 JSON보다 빠르므로 physical column과 동등하다는 가정
- residual path에 optimizer가 쓸 수 있는 min/max/null 통계가 있다는 가정
- extraction/cast 비용이 무시 가능하다는 가정
- residual path 하나만 참조하면 residual column 전체를 읽지 않는다는 가정
- extracted expression join/group/order가 typed column과 같은 planning quality를 가진다는 가정
- Parquet pushdown이나 VARIANT shredding 동작이 native DuckDB table에도 적용된다는 가정

## 참고 자료

- DuckDB Optimizer blog: https://duckdb.org/2024/11/14/optimizers
- DuckDB Indexing guide: https://duckdb.org/docs/current/guides/performance/indexing
- DuckDB EXPLAIN guide: https://duckdb.org/docs/current/guides/meta/explain
- DuckDB SUMMARIZE guide: https://duckdb.org/docs/current/guides/meta/summarize
- DuckDB Execution Format: https://duckdb.org/docs/current/internals/vector
- Why DuckDB: https://duckdb.org/why_duckdb
- DuckDB JSON functions: https://duckdb.org/docs/current/data/json/json_functions
- DuckDB VARIANT type: https://duckdb.org/docs/current/sql/data_types/variant
- DuckDB Parquet overview: https://duckdb.org/docs/current/data/parquet/overview
- DuckDB R-tree indexes: https://duckdb.org/docs/current/core_extensions/spatial/r-tree_indexes
