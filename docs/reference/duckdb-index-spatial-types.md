# STAC Item 스키마를 위한 DuckDB Index, Spatial, Type 검토

## 목적

이 문서는 STAC Item을 physical column과 residual semi-structured content로 나누는 설계를 DuckDB의 index, spatial extension, type system 관점에서 검토한다. 최종 schema를 정하지 않고, 어떤 주장에 근거가 필요하고 어떤 최적화가 실제로 가능한지 정리한다.

## 확인한 사실

### ART index와 planner 사용 조건

- 사실: DuckDB의 built-in index 계열은 자동 min-max index, 즉 zonemap, 그리고 Adaptive Radix Tree index다. zonemap은 일반 typed column에 자동 생성된다. 출처: https://duckdb.org/docs/current/guides/performance/indexing
- 사실: ART index는 point lookup 또는 매우 selective한 query에 적합하다. DuckDB 문서는 대략 0.1% 미만 selectivity를 예로 든다. 출처: https://duckdb.org/docs/current/sql/indexes
- 사실: `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE` constraint는 내부적으로 ART index를 생성한다. 출처: https://duckdb.org/docs/current/guides/performance/indexing
- 사실: ART index scan은 equality와 `IN (...)` predicate에서 고려된다. single-column, non-expression index만 index scan 대상으로 문서화되어 있고, compound/expression index는 ART index scan 대상이 아니다. 출처: https://duckdb.org/docs/current/guides/performance/indexing
- 사실: ART index는 join, aggregation, sorting 성능을 개선하지 않는다고 문서화되어 있다. 출처: https://duckdb.org/docs/current/guides/performance/indexing
- 사실: ART index는 생성 시 memory에 fit해야 하고, 유지 비용이 있다. DuckDB는 bulk load 후 index를 만드는 방식을 권장한다. 출처: https://duckdb.org/docs/current/sql/indexes, https://duckdb.org/docs/current/guides/performance/indexing

해석: field를 physical column으로 둔다고 해서 index 이점이 자동으로 생기지 않는다. ART index는 `(collection, id)` 같은 identity/point lookup에는 검토 가치가 크지만, temporal range, bbox overlap, broad analytical scan, sorting, aggregation을 위한 일반 해법은 아니다.

### Constraint와 index의 관계

- 사실: `PRIMARY KEY`와 `UNIQUE`는 uniqueness를 강제한다. `PRIMARY KEY`는 `NOT NULL`도 포함한다. 출처: https://duckdb.org/docs/current/sql/constraints
- 사실: constraint는 loading/update를 느리게 할 수 있지만 일부 query를 빠르게 할 수 있다. 출처: https://duckdb.org/docs/current/sql/constraints
- 사실: `CREATE TABLE AS SELECT`는 column name/type만 복사하며 constraint, index, default 등을 복사하지 않는다. 출처: https://duckdb.org/docs/current/sql/statements/create_table

해석: `(collection, id)`를 SQL constraint로 강제할지는 query optimization보다 integrity/write semantics의 문제로 먼저 판단해야 한다. DuckDB constraint가 자동 ART index와 update cost를 동반한다는 점도 같이 고려해야 한다.

### update/upsert와 wide row 비용

- 사실: DuckDB는 indexed column이나 in-place update가 어려운 column update를 delete + insert로 처리한다. 문서는 wide table에서 성능 영향이 있을 수 있다고 설명한다. 출처: https://duckdb.org/docs/current/sql/indexes
- 사실: nested value, 예를 들어 `LIST`나 `STRUCT` update도 delete + insert를 사용할 수 있으며, ART index와 결합하면 예상치 못한 constraint violation이 생길 수 있다. 출처: https://duckdb.org/docs/current/sql/data_types/overview
- 사실: DuckDB는 `INSERT ... ON CONFLICT`와 `MERGE INTO`를 지원한다. 출처: https://duckdb.org/docs/current/sql/statements/insert, https://duckdb.org/docs/current/sql/statements/merge_into

해석: STAC ingest가 full replacement upsert 중심이라면, 많은 indexed physical column과 큰 residual `VARIANT`를 가진 wide row는 update 비용을 키울 수 있다. field promotion은 read optimization만이 아니라 write path 비용도 만든다.

### Spatial extension과 `GEOMETRY`

- 사실: `spatial` extension은 geospatial 처리를 주지만 자동으로 load되지 않는다. `INSTALL spatial`, `LOAD spatial`이 필요하다. 출처: https://duckdb.org/docs/current/core_extensions/spatial/overview
- 사실: DuckDB 1.5에서 `GEOMETRY`는 built-in data type이 되었지만, 대부분의 spatial function은 여전히 spatial extension에 있다. 출처: https://duckdb.org/docs/current/sql/data_types/geometry
- 사실: `GEOMETRY`는 Simple Features model을 따르며 Point, LineString, Polygon, Multi* 및 GeometryCollection을 표현할 수 있다. 출처: https://duckdb.org/docs/current/sql/data_types/geometry
- 사실: `GEOMETRY`는 Z/M dimension을 저장할 수 있지만 대부분의 geometry function은 명시되지 않으면 X/Y 외 dimension을 무시한다. 출처: https://duckdb.org/docs/current/sql/data_types/geometry
- 사실: DuckDB execution engine은 geometry coordinate를 Cartesian coordinate로 다룬다. CRS 의미는 application-level이며 transform 함수를 명시적으로 사용해야 한다. 출처: https://duckdb.org/docs/current/sql/data_types/geometry
- 사실: `GEOMETRY` column은 geometry-specific row-group statistics를 유지한다. 현재 문서는 `&&` bounding-box-intersection operator의 optimization을 설명하고, 더 많은 spatial function 최적화는 future work로 언급한다. 출처: https://duckdb.org/docs/current/sql/data_types/geometry

해석: STAC GeoJSON geometry를 physical `GEOMETRY`로 저장하는 것은 spatial SQL과 R-tree 가능성을 주지만, STAC의 CRS84/antimeridian/3D/null geometry 의미론과 DuckDB geometry execution semantics가 완전히 저절로 맞지는 않는다.

### Spatial index

- 사실: DuckDB spatial extension은 `CREATE INDEX ... USING RTREE (geom)` 형태의 R-tree index를 지원한다. 출처: https://duckdb.org/docs/current/core_extensions/spatial/r-tree_indexes
- 사실: R-tree index는 `GEOMETRY` type에만 지원된다. 출처: https://duckdb.org/docs/current/core_extensions/spatial/r-tree_indexes
- 사실: R-tree index scan은 `ST_Intersects`, `ST_Within`, `ST_Contains`, `ST_Covers` 등 문서화된 spatial predicate에서 사용된다. 한 argument는 planning-time constant여야 한다. 출처: https://duckdb.org/docs/current/core_extensions/spatial/r-tree_indexes
- 사실: spatial join 같은 복잡한 query의 R-tree acceleration은 future work로 언급되어 있다. 출처: https://duckdb.org/docs/current/core_extensions/spatial/r-tree_indexes
- 사실: R-tree는 bulk load 후 생성하는 것이 유리하다. update/delete가 많으면 drop/recreate가 필요하다. 출처: https://duckdb.org/docs/current/core_extensions/spatial/r-tree_indexes

해석: STAC API의 bbox/intersects query가 constant query geometry로 컴파일된다면 R-tree가 유효하다. 하지만 spatial join, dynamic geometry predicate, residual geometry extraction에는 같은 이점을 기대하면 안 된다.

### bbox 표현 방식

선택지는 아직 정하지 않는다. 검토해야 할 표현은 다음이다.

- 네 개 scalar column: `xmin`, `ymin`, `xmax`, `ymax`. 일반 `DOUBLE` column이므로 zonemap과 SQL predicate가 단순하다. spatial extension 의존성이 없다.
- `STRUCT(xmin DOUBLE, ymin DOUBLE, xmax DOUBLE, ymax DOUBLE)`: 의미적으로 묶이지만 nested field statistics/pushdown과 update 비용을 확인해야 한다.
- `LIST`/`ARRAY`: STAC JSON의 bbox array shape에 가깝지만 좌표 이름이 사라지고 2D/3D 길이가 convention이 된다.
- geometry envelope: `ST_MakeEnvelope`, `ST_Envelope`, `ST_Extent`를 쓸 수 있고 R-tree와 연결될 수 있으나 extension dependency와 predicate shape 제약이 생긴다. 출처: https://duckdb.org/docs/current/core_extensions/spatial/functions

해석: Parquet/GeoParquet까지 고려하면 bbox는 STAC fidelity, spatial prefilter, GeoParquet covering 중 무엇을 목적으로 하는지 먼저 정해야 한다.

### timestamp와 `TIMESTAMPTZ`

- 사실: DuckDB `TIMESTAMP`는 timezone 없는 microsecond precision timestamp다. `TIMESTAMPTZ`는 timezone-aware timestamp지만 실제 timezone 이름을 저장하지 않고 Unix epoch 기준 instant를 저장한다. 출처: https://duckdb.org/docs/current/sql/data_types/timestamp
- 사실: offset이 있는 string을 `TIMESTAMPTZ`로 cast하면 instant가 명확하다. offset이 있는 string을 `TIMESTAMP WITHOUT TIME ZONE`으로 cast하면 offset이 무시된다. 출처: https://duckdb.org/docs/current/sql/data_types/timestamp
- 사실: `TIMESTAMP_NS WITH TIME ZONE`은 없다. nanosecond precision timezone timestamp는 `TIMESTAMPTZ` 변환 시 precision 손실이 생길 수 있다. 출처: https://duckdb.org/docs/current/sql/data_types/timestamp

해석: STAC `datetime`이 `Z` 또는 UTC offset을 포함한다면 physical temporal column은 `TIMESTAMPTZ`가 더 안전하다. 다만 원문 offset text나 sub-microsecond precision preservation은 별도 요구사항으로 다뤄야 한다.

### Nested type, JSON, VARIANT

- 사실: DuckDB는 `ARRAY`, `LIST`, `MAP`, `STRUCT`, `UNION`, `VARIANT` 같은 nested/composite type을 지원한다. 출처: https://duckdb.org/docs/current/sql/data_types/overview
- 사실: `STRUCT`는 모든 row가 같은 key/layout을 가진다. 출처: https://duckdb.org/docs/current/sql/data_types/struct
- 사실: `LIST`는 variable length지만 element type은 동일해야 한다. 출처: https://duckdb.org/docs/current/sql/data_types/list
- 사실: `MAP`은 row마다 key가 달라도 되지만 key type/value type은 각각 하나다. 없는 key를 bracket extraction하면 `NULL`을 반환한다. 출처: https://duckdb.org/docs/current/sql/data_types/map
- 사실: DuckDB `JSON` logical type은 valid JSON을 보장하지만 물리적으로 `VARCHAR`에 저장된다. whitespace와 key order가 equality에 영향을 줄 수 있고 duplicate key가 허용된다. 출처: https://duckdb.org/docs/current/data/json/json_type
- 사실: `VARIANT`는 per-value type metadata를 가진 typed binary representation이며 row마다 다른 type을 담을 수 있다. 출처: https://duckdb.org/docs/current/sql/data_types/variant
- 사실: DuckDB는 Parquet `VARIANT` read/write와 shredding을 지원한다. 출처: https://duckdb.org/docs/current/sql/data_types/variant

해석: residual metadata는 `STRUCT`보다 `VARIANT`가 STAC extension/provider type drift에 강하다. 그러나 자주 filter/join/order에 쓰이는 stable scalar는 physical column이나 promoted/materialized column이 더 적합할 수 있다.

## ADR 0002에서 봐야 할 점

- ART index는 많은 physical column을 정당화하는 일반 논거가 아니다.
- identity column은 query speed보다 integrity/write semantics 때문에 physical이어야 할 수 있다.
- bbox는 표현 방식이 성능, correctness, GeoParquet compatibility에 영향을 주므로 단순히 `bbox STRUCT`로 확정하면 안 된다.
- `GEOMETRY` physical column은 spatial SQL/R-tree 가능성을 주지만 STAC geometry semantics와 DuckDB spatial limitations를 함께 검토해야 한다.
- `TIMESTAMPTZ`와 STAC datetime normalization 정책은 ADR 또는 schema reference에서 명확히 해야 한다.
- wide schema와 indexed schema는 ingest/upsert cost를 만든다.

## 남은 질문

1. 대표 STAC query에서 ART index, zonemap, geometry stats, R-tree 중 무엇이 실제로 사용되는가?
2. `(collection, id)`는 SQL primary/unique constraint로 강제할 것인가, write function에서만 강제할 것인가?
3. target deployment가 DuckDB 1.5 이상의 `GEOMETRY`, `VARIANT`, spatial extension 동작을 전제로 할 수 있는가?
4. STAC bbox는 2D만 지원할 것인가, 3D/antimeridian/null geometry까지 처리할 것인가?
5. STAC datetime precision과 timezone normalization 요구는 무엇인가?
6. generated column을 `VARIANT`/JSON extraction, bbox, datetime derivation에 안전하게 사용할 수 있는가?
7. residual content를 update할 때 row rewrite와 index maintenance 비용은 어느 정도인가?

## 참고 자료

- DuckDB Indexes: https://duckdb.org/docs/current/sql/indexes
- DuckDB Performance Indexing: https://duckdb.org/docs/current/guides/performance/indexing
- DuckDB Constraints: https://duckdb.org/docs/current/sql/constraints
- DuckDB CREATE INDEX: https://duckdb.org/docs/current/sql/statements/create_index
- DuckDB CREATE TABLE: https://duckdb.org/docs/current/sql/statements/create_table
- DuckDB INSERT: https://duckdb.org/docs/current/sql/statements/insert
- DuckDB MERGE INTO: https://duckdb.org/docs/current/sql/statements/merge_into
- DuckDB Spatial Overview: https://duckdb.org/docs/current/core_extensions/spatial/overview
- DuckDB Geometry Type: https://duckdb.org/docs/current/sql/data_types/geometry
- DuckDB R-tree Indexes: https://duckdb.org/docs/current/core_extensions/spatial/r-tree_indexes
- DuckDB Spatial Functions: https://duckdb.org/docs/current/core_extensions/spatial/functions
- DuckDB Timestamp Types: https://duckdb.org/docs/current/sql/data_types/timestamp
- DuckDB Data Types Overview: https://duckdb.org/docs/current/sql/data_types/overview
- DuckDB STRUCT: https://duckdb.org/docs/current/sql/data_types/struct
- DuckDB LIST: https://duckdb.org/docs/current/sql/data_types/list
- DuckDB MAP: https://duckdb.org/docs/current/sql/data_types/map
- DuckDB JSON Type: https://duckdb.org/docs/current/data/json/json_type
- DuckDB JSON Functions: https://duckdb.org/docs/current/data/json/json_functions
- DuckDB VARIANT Type: https://duckdb.org/docs/current/sql/data_types/variant
