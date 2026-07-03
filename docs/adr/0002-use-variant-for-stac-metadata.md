# STAC Item의 physical schema와 residual VARIANT 분리

## 상태

채택됨

## 배경

이 ADR은 [STAC catalog database model 채택](./0001-catalog-database-model.md)을 전제로 한다.

Item table schema는 이 프로젝트의 핵심 설계 지점이다. STAC Item은 logical JSON contract이고, DuckDB relation은 search, identity, pruning, write semantics를 위한 physical contract다. 어떤 field가 STAC Item에서 required라고 해서 곧바로 global physical column이어야 하는 것은 아니다. 반대로 STAC metadata가 아니어도 catalog operation에 필요하면 physical column이 될 수 있다. 이 구분은 [STAC Item Schema 설계 기준](../reference/item-schema-design-criteria.md)의 기본 전제다.

Physical column 후보는 STAC field requiredness가 아니라 다음 근거를 보고 판단한다.

- STAC API Item Search의 기본 검색 표면: `ids`, `collections`, `bbox`, `intersects`, `datetime`
- [ADR 0003](./0003-define-item-identity-and-write-semantics.md)의 `(collection, id)` identity와 full replacement write semantics
- DuckDB optimizer가 typed physical column에 제공하는 filter pushdown, zonemap, statistics, projection pruning 가능성
- Parquet, GeoParquet, lakehouse profile에서 column statistics, root-level geometry, bbox covering, partitioning, sorting이 요구하는 physical visibility

STAC Item에는 비교적 안정적인 search/identity field와 collection마다 달라지는 long-tail metadata가 함께 들어 있다. `id`, `collection`, spatial field, temporal field는 global physical surface의 강한 후보다. 반면 `eo:*`, `proj:*`, `sar:*`, `sat:*`, provider-specific property, collection-specific asset, custom top-level foreign member는 catalog 전체에서 type과 출현 빈도가 크게 달라질 수 있다. 그래서 모든 metadata를 전역 physical column으로 펴는 방식도, 전체 Item을 단일 semi-structured value에 숨기는 방식도 catalog database model과 잘 맞지 않는다.

이 ADR은 단순히 `VARIANT` 사용 여부를 정하지 않는다. Logical STAC Item과 physical search schema를 분리하고, 최소한의 global search/identity surface와 long-tail metadata 보존 방식을 함께 정한다.

### 기존 사례

[pgSTAC](../reference/pgstac-and-existing-implementations.md)는 core physical field와 JSONB/residual storage를 결합한 선례다. 배포된 v0.9.x 계열은 `id`, `geometry`, `collection`, `datetime`, `end_datetime`, `content JSONB`를 둔다. `main` 계열은 split storage, promoted typed column, hydrate/dehydrate function을 더 적극적으로 사용한다. 이 사례는 core field와 residual content를 분리하는 방향을 뒷받침한다. 다만 PostgreSQL partitioning, btree/GiST/JSONB expression index, PL/pgSQL search function을 DuckDB에 그대로 복사할 수는 없다.

STAC GeoParquet은 STAC Item field와 `properties`를 Parquet column으로 mapping하는 homogeneous 또는 collection-scoped format에 가깝다. 특정 collection이나 비슷한 schema를 가진 Item 집합에는 유리하다. 하지만 여러 collection을 하나의 mutable catalog table에 섞으면 union schema가 넓어지고 sparse column과 schema migration 부담이 커진다. Parquet/GeoParquet 관점에서는 [physical visibility](../reference/parquet-geoparquet-lakehouse.md)가 중요하지만, 그 사실이 모든 STAC property의 global flatten을 정당화하지는 않는다.

DuckDB의 `VARIANT`는 row별 type information을 가진 semi-structured representation이다. JSON text보다 residual metadata 후보로 적합하며, Parquet profile에서는 shredding으로 일부 path를 typed column처럼 노출할 수도 있다. 다만 [DuckDB 쿼리 최적화 검토](../reference/duckdb-query-optimization.md)가 정리한 것처럼, native DuckDB table의 `VARIANT` path query가 typed physical column과 같은 filter pushdown, statistics, zonemap, projection pruning을 받는다고 가정하면 안 된다.

## 대안

### 모든 metadata를 physical column으로 flatten

STAC property, extension field, provider-specific field, asset/link metadata를 가능한 한 physical column으로 승격하는 방식이다. Homogeneous dataset이나 curated GeoParquet export에는 SQL ergonomics와 columnar scan 측면에서 장점이 있다.

하지만 heterogeneous multi-collection catalog에서는 한계가 뚜렷하다. Extension과 provider field가 늘 때마다 global schema가 넓어지고, 대부분의 collection에서 비어 있는 sparse column이 늘어난다. 새 field가 들어올 때 schema migration, backfill, type conflict 처리도 필요하다. STAC에서 required이거나 자주 보이는 field라는 이유만으로 catalog-wide physical column을 늘리면 write path와 schema evolution 비용이 빠르게 커진다.

### 전체 STAC Item을 단일 JSON 또는 VARIANT로 저장

입력 Item 전체를 하나의 semi-structured value로 저장하는 방식이다. 구현은 단순하고 logical round-trip도 설명하기 쉽다.

그러나 이 방식은 [ADR 0001](./0001-catalog-database-model.md)이 요구한 catalog database model과 맞지 않는다. `id`, `collection`, geometry, bbox, temporal field까지 모두 path extraction에 의존하게 되고, `(collection, id)` identity, STAC API 기본 검색, file/row-group pruning, projection pruning의 표면이 약해진다. `VARIANT`는 JSON text보다 나은 표현이다. 그렇다고 hot predicate와 identity key를 residual path 뒤에 숨겨도 된다는 근거가 되지는 않는다. `VARIANT`만으로 byte-for-byte original JSON preservation을 보장하지도 않는다.

### 영역별 VARIANT column으로 분리

`properties`, `assets`, `links`, `stac_extensions`, `foreign_members` 같은 STAC 영역을 각각 `VARIANT` column으로 저장하는 방식이다. STAC 구조와 query path가 더 명확하고, split storage나 promoted field 설계로 확장하기 쉽다.

다만 이 ADR 단계에서는 schema를 지나치게 구체화한다. 어떤 영역을 column으로 분리할지, top-level `stac_version`과 `stac_extensions`를 어떻게 둘지, assets와 links를 typed nested column으로 둘지, foreign member를 어디에 둘지 아직 결정할 근거가 부족하다. column 수가 늘수록 dehydrate/hydrate invariant, source of truth, migration/backfill 규칙도 같이 늘어난다.

### Core physical column과 residual content VARIANT 결합

검색과 identity에 필요한 최소 global surface는 physical column으로 노출하고, 나머지 STAC metadata는 단일 `content VARIANT`에 residual content로 저장하는 방식이다.

이 방식은 full flatten과 full JSON/VARIANT 사이의 절충안이다. `id`, `collection`, spatial, temporal search surface는 relation schema에 드러내고, collection별 long-tail metadata는 semi-structured value로 보존한다. 자주 쓰이고 type이 안정적인 field는 후속 promoted/materialized column 또는 explicit shredding으로 다룬다. 이 ADR에서는 이 대안을 선택한다.

## 결정

Logical STAC Item contract와 physical storage/search contract를 분리한다. Item relation은 의미상 유효한 STAC Item을 hydrate/export할 수 있어야 한다. 그렇다고 STAC JSON object의 모든 field가 같은 방식으로 physical column이 되는 것은 아니다.

Item relation은 core search/identity surface를 physical column으로 노출한다. 이 ADR에서 강한 physical 후보로 두는 logical field는 다음과 같다.

- `id`
- `collection`
- `geometry` 및 `bbox`에서 파생되는 spatial search surface
- `datetime`, `start_datetime`, `end_datetime`에서 파생되는 temporal search surface

`id`와 `collection`은 ADR 0003의 `(collection, id)` identity와 write semantics 때문에 physical representation이 필요하다. Spatial field와 temporal field는 STAC API Item Search의 기본 검색 표면이며, geometry exact predicate, bbox prefilter/statistics, temporal interval overlap을 지원해야 한다. 다만 exact column name, DuckDB type, constraint, index, sort/partition key는 이 ADR에서 확정하지 않는다. 특히 bbox와 temporal representation은 [STAC query semantics](../reference/stac-query-semantics.md)와 [DuckDB spatial/type 제약](../reference/duckdb-index-spatial-types.md)을 반영해 별도로 정해야 한다.

Physical column으로 분해하지 않은 STAC metadata는 단일 `content VARIANT`에 residual content로 저장한다. `content`는 full raw STAC Item의 중복 사본이 아니다. Ingest 시 physical column으로 뽑은 값은 residual에서 제거하거나 canonical residual shape로 옮긴다. Export/hydrate 시에는 physical column과 `content`를 합쳐 의미상 같은 STAC Item을 만든다.

`content`에는 collection-specific, extension-specific, provider-specific metadata가 들어갈 수 있다. 아직 physical column으로 승격하지 않은 `properties`, `assets`, `links`, `stac_extensions`, top-level foreign member 정보도 여기에 포함될 수 있다. 이 목록은 residual content의 범위를 설명할 뿐, 내부 shape를 확정하는 schema가 아니다.

`VARIANT`는 JSON text보다 DuckDB-native에 가까운 semi-structured representation으로 사용한다. Parquet 또는 lakehouse profile에서 backend가 지원하면 `VARIANT` shredding으로 특정 path를 physical optimization에 노출한다. Shredding은 promotion 전략의 한 형태일 뿐, base Item schema 설계를 대체하지 않는다.

Promoted/materialized column은 별도 정책으로 다룬다. Promotion 기준은 extension popularity가 아니라 queryable contract, workload evidence, type stability, selectivity, write/update cost다. Queryables는 physical column, residual path, synthesized value, collection-specific promoted field를 모두 가리킬 수 있으므로, physical schema와 1:1로 묶지 않는다.

Operational metadata는 STAC metadata와 분리한다. `item_hash`, ingest timestamp, source URI, source ETag, validation status 같은 값은 catalog operation을 위한 physical column이 될 수 있다. 그러나 hydrated STAC Item에 그대로 들어가는 residual content로 취급하지 않는다.

이 ADR은 다음 사항을 확정하지 않는다.

- bbox 표현: 네 개 scalar column, `STRUCT`, `ARRAY`/`LIST`, geometry envelope, GeoParquet covering column 중 무엇을 쓸지
- temporal 표현: `datetime`, `start_datetime`, `end_datetime`, `datetime_is_range`, `TIMESTAMPTZ`, precision/offset 보존 규칙을 어떻게 둘지
- `stac_version`, `stac_extensions`, `properties`, `assets`, `links`, `foreign_members`를 split column으로 둘지
- promoted/materialized column과 queryable registry의 선언, refresh, backfill, drop 정책
- byte-for-byte original JSON preservation을 위해 raw source bytes/text를 별도 보존할지
- SQL constraint, ART/R-tree index, sort key, partition key를 어떤 profile에서 적용할지

## 결과

- 내부 Item relation은 여러 collection에 걸쳐 작고 안정적인 global schema를 유지한다.
- `id`, `collection`, spatial, temporal search surface를 physical schema에 드러내므로 catalog identity, STAC API 기본 검색, projection/filter pruning을 설계할 수 있는 기반이 생긴다.
- Long-tail STAC metadata는 `content VARIANT`로 보존한다. 따라서 unknown extension, provider field, asset/link metadata, foreign member를 잃지 않고 의미상 같은 STAC Item으로 hydrate할 수 있다.
- 전체 Item을 단일 `VARIANT`로 저장하지 않으므로 core search와 identity가 residual path extraction에만 의존하지 않는다.
- 모든 STAC field를 flatten하지 않으므로 heterogeneous catalog에서 wide sparse schema와 빈번한 global migration을 피한다.
- `content`가 residual content이므로 dehydrate/hydrate logic이 필수다. Physical column과 residual content의 source of truth, conflict handling, promotion/demotion migration도 후속 schema 설계에서 정해야 한다.
- Queryables와 promoted/materialized column 정책이 별도로 필요하다. 자주 검색되고 type이 안정적인 residual path는 workload evidence에 따라 physical column, materialized column, shredded `VARIANT`, view/macro 중 하나로 노출한다.
- Native DuckDB table, Parquet export, GeoParquet mirror, lakehouse profile마다 가능한 최적화가 다르다. Parquet `VARIANT` shredding이나 GeoParquet bbox covering이 가능하더라도 native table의 `VARIANT` path query가 physical column과 동등하게 최적화된다고 쓰지 않는다.
- `content VARIANT`는 semantic STAC round-trip의 일부다. Exact source JSON preservation이 필요하면 raw source/audit representation을 별도로 설계해야 한다.

Item table의 exact schema와 storage profile별 physical layout은 별도 ADR 또는 reference 문서에서 정의한다.
