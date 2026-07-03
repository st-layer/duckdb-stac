# pgSTAC와 기존 STAC 구현 사례 검토

## 목적

이 문서는 [ADR 0002](../adr/0002-use-variant-for-stac-metadata.md)를 재검토하기 위해 pgSTAC와 다른 STAC catalog 구현의 metadata storage, indexing, query 처리 방식을 정리한다. pgSTAC의 선택을 그대로 복사하기 위한 문서가 아니라, PostgreSQL/JSONB 기반 설계 중 무엇이 DuckDB/VARIANT로 이전 가능하고 무엇이 아닌지 구분하기 위한 참고 문서다.

주의할 점: pgSTAC의 latest release 계열과 current `main`은 구조가 크게 다르다. v0.9.11은 slimmed item payload를 `content JSONB`로 저장하고 core field를 physical column으로 둔다. current `main`은 split storage, fragment deduplication, residual JSONB, promoted typed column, hydrate/dehydrate function을 포함한다. `main`은 설계 증거로는 유용하지만, 배포된 stable behavior로 단정하면 안 된다.

## 확인한 사실

### pgSTAC item storage model

- 사실: pgSTAC v0.9.11 `items` table은 `id`, `geometry`, `collection`, `datetime`, `end_datetime`, `content JSONB`, `private JSONB`를 가진다. table은 `collection`으로 partition된다. `content_dehydrate`는 physical column을 추출하고 `content_slim(content)`를 `content`에 저장한다. 출처: https://github.com/stac-utils/pgstac/blob/v0.9.11/src/pgstac/sql/003a_items.sql
- 사실: v0.9.11의 non-core queryable path는 명시적 `property_path`가 없으면 `content->'properties'` expression으로 resolve된다. 출처: https://github.com/stac-utils/pgstac/blob/v0.9.11/src/pgstac/sql/002a_queryables.sql
- 사실: pgSTAC `main`의 `items` table은 `id`, `geometry`, `collection`, `datetime`, `end_datetime`, `datetime_is_range`, `stac_version`, `stac_extensions`, `bbox`, `links`, `assets`, `properties`, `extra`, `pgstac_updated_at`, `item_hash`, `private`, `link_hrefs`, 그리고 많은 promoted property column을 포함한다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/003a_items.sql
- 사실: pgSTAC `main`에는 `item_fragments`, `items_deleted_log`, `item_field_registry` 같은 helper table도 있다. `item_fragments`는 collection-scoped deduplicated fragment payload를 hash로 저장한다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/003a_items.sql
- 사실: `collections` table도 raw collection `content JSONB`, generated `id`, `geometry`, `datetime`, `end_datetime`, `fragment_config`, `private`, `partition_trunc` 등을 가진다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/002_collections.sql
- 사실: pgSTAC promoted fields 문서는 promoted field가 correctness requirement가 아니라 performance optimization이라고 설명한다. non-promoted field는 `properties` JSONB에 남아 있고 CQL2로 여전히 query 가능하다. promoted field는 typed native column으로 옮겨 index-only scan을 가능하게 한다. 출처: https://stac-utils.github.io/pgstac/promoted-fields/
- 사실: pgSTAC `main`은 `promoted_item_property_defs()`와 `promoted_queryables_defaults()`로 promoted field registry를 SQL 안에 둔다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/002a_queryables.sql

해석: pgSTAC는 raw JSONB만 저장하는 선례가 아니다. release 계열도 core field를 physical column으로 분리하고, `main`은 더 적극적으로 split/promote한다.

### pgSTAC index와 query strategy

- 사실: v0.9.11과 `main` 모두 `items`에 `(datetime DESC, end_datetime ASC)` btree index와 GiST geometry index를 정의한다. 출처: https://github.com/stac-utils/pgstac/blob/v0.9.11/src/pgstac/sql/003a_items.sql, https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/003a_items.sql
- 사실: pgSTAC `main`은 `partition_stats`에 per-partition temporal range, spatial extent, row estimate, last-updated metadata를 저장하고, temporal/spatial stats index를 둔다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/003b_partitions.sql
- 사실: pgSTAC docs는 default index가 `id`, `datetime`, `collection`, `geometry`를 cover한다고 설명한다. 추가 property index는 `queryables.property_wrapper`, `queryables.property_index_type`로 설정할 수 있다. 출처: https://stac-utils.github.io/pgstac/pgstac/#pgstac-indexes--queryables
- 사실: docs는 index가 너무 많으면 ingest speed와 performance에 악영향을 줄 수 있다고 경고한다. 출처: https://stac-utils.github.io/pgstac/pgstac/#indexing
- 사실: `queryables` table은 API metadata이면서 physical optimization control이다. `name`, `collection_ids`, `definition`, `property_path`, `property_wrapper`, `property_index_type` 등을 가진다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/002a_queryables.sql
- 사실: pgSTAC search는 단순 filtered scan이 아니다. `stac_search_to_where`, `search_to_cql2`, `cql2_query`, `where_stats`, `search_page` 등이 search JSON을 SQL WHERE, count/estimate, keyset pagination, partition pruning, field projection으로 변환한다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/004_search.sql
- 사실: pgSTAC docs는 context/count 계산이 큰 database에서 비싸며, pgSTAC가 datetime-sorted item search와 작은 page 반환에 최적화되어 있다고 설명한다. 출처: https://stac-utils.github.io/pgstac/pgstac/#pgstac-settings-variables

해석: pgSTAC의 성능 전략은 PostgreSQL partitioning, btree/GiST/JSONB expression index, queryable-driven DDL, keyset pagination, cached stats의 조합이다. DuckDB에 그대로 이전할 수 없다.

### Queryables와 CQL2/filter 처리

- 사실: pgSTAC은 `queryables` table과 `get_queryables()` 함수로 Queryables를 노출한다. queryables는 global 또는 collection-specific일 수 있다. 출처: https://stac-utils.github.io/pgstac/pgstac/#queryable-metadata
- 사실: pgSTAC은 `missing_queryables`로 item sample과 STAC extension schema를 비교해 누락 queryable 후보를 추론할 수 있다. 출처: https://stac-utils.github.io/pgstac/pgstac/#queryable-metadata
- 사실: `cql2_query`는 temporal predicate, spatial predicate, array operator, comparison operator, full-text `q`, property lookup을 처리한다. `additional_properties`가 false이면 queryables에 없는 property는 거부한다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/002b_cql.sql
- 사실: older STAC Query extension은 CQL2로 변환된다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/002b_cql.sql

해석: Queryables는 physical schema의 결과가 아니라 API contract와 optimization policy의 중간 layer다. DuckDB에서도 queryable registry는 필요할 가능성이 높지만, 이것이 곧 index DDL 자동 생성으로 이어질 필요는 없다.

### Ingest, hydrate, dehydrate consistency

- 사실: pgSTAC `main`의 `003a_items.sql`는 promoted column 추가/삭제 시 `items` DDL, `content_dehydrate`, `promoted_item_property_defs`, `promoted_properties_from_item`, content-change comparison, staging dehydrate를 함께 고쳐야 한다고 주석으로 명시한다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/003a_items.sql
- 사실: `content_dehydrate(content jsonb)`는 STAC item에서 core field, item hash, split top-level JSONB column, residual properties, residual extra, typed promoted column, link_hrefs를 추출한다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/003a_items.sql
- 사실: `content_hydrate`는 split column과 optional `item_fragments`를 합쳐 full STAC JSON을 재구성한다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/003a_items.sql
- 사실: ingest는 unlogged staging table을 사용한다. staging trigger가 partition을 준비하고 insert/ignore/upsert를 처리한다. upsert/update는 delete 후 insert 방식으로 동작한다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/003a_items.sql
- 사실: `item_hash`는 ingest function 경로로 들어온 item의 canonical hash이며, raw SQL update는 hash를 갱신하지 않는다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/003a_items.sql

해석: physical column과 residual representation을 중복/분리하는 순간 hydrate/dehydrate invariant가 핵심 complexity가 된다. promoted field가 많아질수록 schema, ingest, hydration, migration이 동시에 바뀐다.

### Partitioning과 migration rationale

- 사실: pgSTAC은 기본적으로 collection별 partition을 사용하고, collection별로 year/month temporal subpartition을 설정할 수 있다. docs는 partition을 수십만 row 이하로 유지하고 과도한 partitioning을 피하라고 권장한다. 출처: https://stac-utils.github.io/pgstac/pgstac/#pgstac-partitioning
- 사실: SQL은 collection list partition과 optional datetime range subpartition을 생성한다. 출처: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/003b_partitions.sql
- 사실: public docs는 pgSTAC 0.5.0부터 collection partitioning이 default가 되었다고 설명한다. 출처: https://stac-utils.github.io/pgstac/pgstac/#pgstac-partitioning
- 사실: promoted fields docs는 native typed column promotion의 이유를 curated/stable/widely used field의 typed comparison과 index-only scan이라고 설명한다. 출처: https://stac-utils.github.io/pgstac/promoted-fields/

더 확인할 점: v0.9.11 `content JSONB` 모델에서 `main` split/promoted/fragments 모델로 이동한 전체 설계 ADR 또는 rationale 문서는 찾지 못했다. SQL 주석, promoted-fields docs, changelog를 조합해야 한다.

### 다른 구현과 tooling

- 사실: `stac-fastapi-pgstac`은 pgSTAC front end다. README는 request/data validation과 link 추가는 API layer가 하고, 검색/처리는 pgSTAC SQL/PLpgSQL 함수가 한다고 설명한다. 출처: https://github.com/stac-utils/stac-fastapi-pgstac
- 사실: `stac-fastapi`는 API framework이며 storage backend는 구현체가 선택한다. widely used backend로 pgSTAC과 Elasticsearch/OpenSearch를 언급한다. 출처: https://github.com/stac-utils/stac-fastapi
- 사실: Franklin docs는 Postgres에 data를 저장하고 pgSTAC database를 docker-compose로 띄울 수 있다고 설명한다. 출처: https://azavea.github.io/franklin/docs/introduction
- 사실: Microsoft Planetary Computer public STAC root는 Item Search, Fields, Query, Sort, Queryables, OGC API Features, CQL2 conformance를 advertise한다. 그러나 public endpoint만으로 backend schema는 알 수 없다. 출처: https://planetarycomputer.microsoft.com/api/stac/v1
- 사실: Earth Search v1은 stac-server를 사용하며, stac-server README는 AWS Lambda/API Gateway + AWS OpenSearch Service 기반이라고 설명한다. 출처: https://earth-search.aws.element84.com/v1, https://github.com/stac-utils/stac-server
- 사실: STAC GeoParquet tooling은 STAC JSON, GeoParquet, pgSTAC, Delta Lake 간 변환을 다룬다. STAC GeoParquet spec은 대부분 STAC Item field와 properties를 column으로 mapping하고 homogeneous collection을 권장한다. 출처: https://github.com/stac-utils/stac-geoparquet, https://radiantearth.github.io/stac-geoparquet-spec/latest/

해석: 성공적인 STAC search 구현은 pgSTAC식 relational JSONB/index뿐 아니라 search engine backend도 존재한다. DuckDB 설계에서는 API server indexing보다 analytical scan, local catalog, Parquet/lakehouse export와의 조합성을 중심으로 봐야 한다.

## DuckDB 설계에서 봐야 할 점

- pgSTAC는 `core physical column + residual content`의 중요한 선례지만 PostgreSQL index/partitioning 전제를 그대로 DuckDB에 가져올 수 없다.
- pgSTAC의 promoted field 목록은 그대로 복사할 대상이 아니라, workload와 DuckDB columnar optimization에 맞춰 재평가할 후보군이다.
- queryables registry 개념은 DuckDB에서도 유용하다. 다만 pgSTAC처럼 queryables가 곧 index DDL을 의미할 필요는 없다.
- pgSTAC hydrate/dehydrate 모델은 physical column과 residual content를 결합할 때 필요한 invariant의 복잡도를 보여준다.
- split storage 또는 promoted field를 늘릴수록 migration/backfill/consistency cost가 커진다.
- fragment deduplication은 DuckDB columnar compression, Parquet encoding, VARIANT shredding과 비교한 뒤 필요성을 판단해야 한다.
- STAC GeoParquet는 collection-scoped homogeneous dataset에 유리한 flatten 방향을 보여주지만, global mutable catalog schema와는 목적이 다르다.

## 남은 질문

1. ADR 0002에서 참고할 pgSTAC baseline은 v0.9.11인가, current `main`인가, 향후 release인가?
2. pgSTAC `main`의 split-storage/queryables/index behavior는 실제 release에서 안정화된 것인가?
3. 이 프로젝트의 primary workload는 STAC API paged search인가, local analytical SQL인가, GeoParquet 변환인가, lakehouse catalog인가?
4. DuckDB에서 pgSTAC promoted field 중 어떤 field가 실제로 high-value physical column인가?
5. residual content는 하나의 `VARIANT`인가, `properties`/`assets`/`links`/`extra` split VARIANT인가, typed nested column과 residual의 혼합인가?
6. DuckDB의 `VARIANT` extraction이 충분히 빠른지, 자주 쓰는 field는 physical/published queryable로 승격해야 하는지 benchmark가 필요하다.
7. DuckDB R-tree가 STAC spatial workload에 실질적으로 도움이 되는가?
8. fragment deduplication이 DuckDB compression과 Parquet shredding 이후에도 이득이 있는가?
9. public STAC API capability와 backend schema evidence를 혼동하지 않도록 어떤 1차 자료를 더 확인해야 하는가?

## 참고 자료

- pgSTAC repository: https://github.com/stac-utils/pgstac
- pgSTAC v0.9.11 item SQL: https://github.com/stac-utils/pgstac/blob/v0.9.11/src/pgstac/sql/003a_items.sql
- pgSTAC v0.9.11 queryables SQL: https://github.com/stac-utils/pgstac/blob/v0.9.11/src/pgstac/sql/002a_queryables.sql
- pgSTAC main item SQL: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/003a_items.sql
- pgSTAC main collections SQL: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/002_collections.sql
- pgSTAC main queryables SQL: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/002a_queryables.sql
- pgSTAC main CQL SQL: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/002b_cql.sql
- pgSTAC main partition SQL: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/003b_partitions.sql
- pgSTAC main search SQL: https://github.com/stac-utils/pgstac/blob/main/src/pgstac/sql/004_search.sql
- pgSTAC docs: https://stac-utils.github.io/pgstac/pgstac/
- pgSTAC promoted fields docs: https://stac-utils.github.io/pgstac/promoted-fields/
- stac-fastapi: https://github.com/stac-utils/stac-fastapi
- stac-fastapi-pgstac: https://github.com/stac-utils/stac-fastapi-pgstac
- Franklin docs: https://azavea.github.io/franklin/docs/introduction
- Microsoft Planetary Computer STAC root: https://planetarycomputer.microsoft.com/api/stac/v1
- Earth Search v1 STAC root: https://earth-search.aws.element84.com/v1
- stac-server: https://github.com/stac-utils/stac-server
- stac-geoparquet: https://github.com/stac-utils/stac-geoparquet
- STAC GeoParquet spec: https://radiantearth.github.io/stac-geoparquet-spec/latest/
- DuckDB VARIANT docs: https://duckdb.org/docs/current/sql/data_types/variant
- DuckDB indexes docs: https://duckdb.org/docs/current/sql/indexes
- DuckDB R-tree docs: https://duckdb.org/docs/current/core_extensions/spatial/r-tree_indexes
