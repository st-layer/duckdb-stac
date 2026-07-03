# STAC Query Semantics와 Item Schema 설계

## 목적

이 문서는 STAC Item과 STAC API query semantics가 physical column과 residual `VARIANT` 설계에 주는 영향을 정리한다. 이 문서는 schema 결정문이 아니라 [ADR 0002](../adr/0002-use-variant-for-stac-metadata.md)의 전제를 검토하기 위한 참고 문서다.

주요 출처는 STAC Item Specification v1.1.0, STAC API Item Search v1.0.0, STAC API extension 문서다. 실제 catalog는 STAC version과 extension version이 섞일 수 있으므로 version mix 자체도 설계 변수다.

## 확인한 사실

### STAC Item object shape

- 사실: STAC Item은 GeoJSON `Feature`에 STAC-specific field와 foreign member를 더한 객체다. 필요한 field를 모두 포함한 JSON object는 유효한 STAC Item이다. 출처: https://github.com/radiantearth/stac-spec/blob/v1.1.0/item-spec/item-spec.md
- 사실: STAC Item JSON Schema v1.1.0은 `stac_version`, `id`, `links`, `assets`, `properties`를 요구하고, GeoJSON에서 `type`, `geometry`, `bbox`, `properties`를 상속한다. `geometry`는 required이며, `geometry`가 non-null이면 `bbox`가 required이고, `geometry`가 null이면 `bbox`는 허용되지 않는다. 출처: https://schemas.stacspec.org/v1.1.0/item-spec/json-schema/item.json
- 사실: `stac_extensions`는 optional top-level array다. `collection`은 collection link가 있을 때 required이고, Item이 Collection에 속하는 것이 강하게 권장된다. 일반적으로 `(collection, id)`가 globally unique tuple로 쓰인다. 출처: https://github.com/radiantearth/stac-spec/blob/v1.1.0/item-spec/item-spec.md, https://github.com/radiantearth/stac-api-spec/blob/v1.0.0/implementation.md
- 사실: Item metadata는 top-level field, `properties`, `assets`, `links`, foreign member로 나뉜다. STAC Common Metadata field는 Item `properties`, Asset, Collection Asset에 나타날 수 있다. 출처: https://github.com/radiantearth/stac-spec/blob/v1.1.0/commons/common-metadata.md
- 사실: `assets`는 asset key에서 Asset Object로 가는 map이다. 각 Asset은 최소 `href`를 가지며 title, description, type, roles, common metadata, extension field를 가질 수 있다. `links`는 `rel`, `href`를 가진 Link Object array다. 출처: https://github.com/radiantearth/stac-spec/blob/v1.1.0/item-spec/item-spec.md
- 사실: GeoJSON은 foreign member를 허용하고 JSON object member order는 의미가 없다고 본다. 출처: https://www.rfc-editor.org/rfc/rfc7946

해석: STAC logical validity와 physical column 필요성은 별개다. 어떤 field가 STAC required라는 사실만으로 global physical column이어야 한다고 결론낼 수 없다.

### `datetime`, `start_datetime`, `end_datetime`

- 사실: `properties.datetime`은 모든 STAC Item에 required지만 `null`일 수 있다. `datetime`이 `null`이면 `start_datetime`과 `end_datetime`이 required다. 모든 STAC datetime은 UTC와 RFC 3339 date-time format을 권장한다. 출처: https://github.com/radiantearth/stac-spec/blob/v1.1.0/item-spec/item-spec.md
- 사실: `start_datetime`과 `end_datetime`은 pair field다. 하나를 쓰면 다른 하나도 필요하다. 이 둘은 inclusive interval bound이며 `datetime`과 mutually exclusive가 아니다. 출처: https://github.com/radiantearth/stac-spec/blob/v1.1.0/commons/common-metadata.md
- 사실: STAC API Item Search의 `datetime` parameter는 OGC API - Features syntax를 따른다. 단일 RFC 3339 datetime 또는 `/`로 나뉜 interval을 쓸 수 있고, open interval은 `..` 또는 빈 쪽으로 표현할 수 있다. 출처: https://github.com/radiantearth/stac-api-spec/blob/v1.0.0/item-search/README.md
- 사실: OGC API - Features는 datetime matching을 temporal intersection으로 정의한다. interval query는 timestamp feature가 interval 안에 있거나 interval feature와 overlap하면 match된다. 출처: https://docs.ogc.org/is/17-069r3/17-069r3.html#_parameter_datetime

해석: 하나의 physical `datetime` column만으로 STAC temporal semantics를 충분히 표현하기 어렵다. point time, interval start, interval end, `datetime = null` 여부, overlap predicate를 함께 고려해야 한다.

### Geometry, bbox, CRS, null geometry, antimeridian

- 사실: STAC Item `geometry`는 GeoJSON Geometry Object 또는 `null`이다. STAC은 RFC 7946 geometry semantics를 따르지만 `GeometryCollection`은 허용하지 않는다. 좌표는 WGS84/OGC CRS84 longitude/latitude 또는 longitude/latitude/elevation이다. 출처: https://github.com/radiantearth/stac-spec/blob/v1.1.0/item-spec/item-spec.md
- 사실: STAC Item `bbox`는 2D 또는 3D이며 길이는 `2*n`이다. schema상 4개 또는 6개 numeric value다. 출처: https://schemas.stacspec.org/v1.1.0/item-spec/json-schema/item.json
- 사실: RFC 7946 bbox는 antimeridian을 crossing할 때 east longitude가 west longitude보다 작을 수 있다. 출처: https://www.rfc-editor.org/rfc/rfc7946
- 사실: STAC compliant API는 intersection operation을 Item `geometry`로 계산해야 하며 `bbox`로 계산하면 안 된다. 출처: https://github.com/radiantearth/stac-spec/blob/v1.1.0/item-spec/item-spec.md
- 사실: STAC API Item Search는 `bbox` 또는 `intersects` 중 하나를 받으며, 둘 다 있으면 `400 Bad Request`다. `bbox`는 2D/3D를 허용하고, 3D bbox로 2D geometry를 filter하면 2D geometry의 elevation은 0으로 간주한다. 출처: https://github.com/radiantearth/stac-api-spec/blob/v1.0.0/item-search/README.md
- 사실: Projection extension은 `proj:code`, `proj:geometry`, `proj:bbox`, `proj:centroid`, `proj:shape`, `proj:transform` 등을 정의하며, 이 값들은 Item Properties 또는 Assets에 있을 수 있고 EPSG:4326이 아닐 수 있다. 출처: https://github.com/stac-extensions/projection

해석: `geometry`와 `bbox`는 둘 다 spatial query에 중요하지만 역할이 다르다. `bbox`는 prefilter와 metadata/statistics에 유리할 수 있으나 exact STAC intersects semantics는 `geometry` 기준이다. antimeridian과 null geometry 때문에 단순 `xmin <= xmax` invariant는 위험하다.

### STAC API Item Search parameters

- 사실: STAC API Item Search는 cross-collection `/search`를 정의한다. `GET /search`는 required, `POST /search`는 optional이지만 권장된다. response는 STAC ItemCollection, 즉 GeoJSON FeatureCollection이다. 출처: https://github.com/radiantearth/stac-api-spec/blob/v1.0.0/item-search/README.md
- 사실: core search parameter는 `limit`, `bbox`, `datetime`, `intersects`, `ids`, `collections`다. GET은 comma-separated value, POST는 JSON array를 사용한다. 출처: https://github.com/radiantearth/stac-api-spec/blob/v1.0.0/item-search/README.md
- 사실: `ids`는 Item ID filter이고 `collections`는 Collection ID filter다. Item ID는 Collection 안에서만 unique하면 되므로 `id` 단독은 global identity key가 아니다. 출처: https://github.com/radiantearth/stac-spec/blob/v1.1.0/item-spec/item-spec.md
- 사실: Query extension은 Item properties에 대한 `query` parameter를 추가하지만, 더 표준화되고 표현력이 큰 Filter extension 사용을 권장한다. 출처: https://github.com/stac-api-extensions/query
- 사실: Filter extension은 CQL2 filter를 추가한다. baseline은 logical/comparison operator, `IS NULL`, CQL2 Text 또는 JSON 중 하나를 포함한다. 선택 conformance class는 spatial, temporal, array, arithmetic, property-property operation을 추가한다. 출처: https://github.com/stac-api-extensions/filter
- 사실: Sort extension은 `sortby`를 추가한다. top-level field 중 sortable로 이름이 언급된 것은 `id`와 `collection`이고, Item Properties의 supported attribute도 sort 가능하다. 모든 attribute sorting을 구현할 필요는 없다. 출처: https://github.com/stac-api-extensions/sort
- 사실: Fields extension은 response field include/exclude를 추가한다. 기본 response는 모든 field를 반환한다. `fields`는 hint이며, required field를 제외하면 유효한 STAC Item이 아닐 수 있다. 출처: https://github.com/stac-api-extensions/fields

해석: core Item Search는 `id`, `collection`, spatial, temporal field를 강하게 드러내지만, Query/Filter/Sort/Fields/Queryables는 Item Properties와 synthesized value까지 검색 표면을 확장한다.

### Queryables와 CQL2

- 사실: Filter extension은 `/queryables`와 `/collections/{collectionId}/queryables` endpoint를 요구한다. Queryables는 CQL2 filter expression에서 사용할 수 있는 term을 JSON Schema로 설명한다. 출처: https://github.com/stac-api-extensions/filter#queryables
- 사실: 기본적으로 advertised queryable만 filter expression에 사용할 수 있지만, `additionalProperties: true`면 schema에 없는 syntactically valid property name도 허용할 수 있다. Item에 해당 attribute가 없으면 value는 `null`로 간주된다. 출처: https://github.com/stac-api-extensions/filter#queryables
- 사실: basic STAC Queryables document는 최소한 `id`, `collection`, `geometry`, `datetime`을 포함해야 한다. Item `properties` field는 `properties.` prefix 없이 `eo:cloud_cover`처럼 노출하는 것이 좋다. 출처: https://github.com/stac-api-extensions/filter#queryables
- 사실: Queryables는 alias 또는 synthesized field일 수 있다. 예를 들어 asset/band에서 합성한 `assets_bands` 같은 queryable이 가능하다. 출처: https://github.com/stac-api-extensions/filter#queryables

해석: physical column name과 queryable name은 1:1 대응이 아닐 수 있다. Queryables는 global일 수도, collection-specific일 수도, synthesized일 수도 있다. 따라서 physical promotion은 extension popularity보다 queryable contract와 workload를 근거로 해야 한다.

### 자주 검색될 수 있는 extension/common field

- 사실: STAC Common Metadata는 `created`, `updated`, `platform`, `instruments`, `constellation`, `mission`, `gsd`, `bands`, `nodata`, `data_type`, `statistics`, `unit` 등을 정의한다. 출처: https://github.com/radiantearth/stac-spec/blob/v1.1.0/commons/common-metadata.md
- 사실: EO extension은 `eo:cloud_cover`, `eo:snow_cover`, band 관련 field를 정의한다. 출처: https://github.com/stac-extensions/eo
- 사실: View extension은 off-nadir, incidence, sun angle 등 angle field를 정의한다. 출처: https://github.com/stac-extensions/view
- 사실: SAR extension은 polarization, instrument mode, frequency band, resolution, observation direction 등을 정의한다. 출처: https://github.com/stac-extensions/sar
- 사실: Satellite extension은 orbit state, absolute/relative orbit 등을 정의한다. 출처: https://github.com/stac-extensions/sat
- 사실: Product extension은 `product:type`, timeliness, status 등을 정의한다. 출처: https://github.com/stac-extensions/product

해석: 이 field들은 queryable 후보일 수 있지만, 그 자체로 global physical column이라는 뜻은 아니다. Item Properties, Assets, Bands, Collection summaries, synthesized queryables 중 어디에 존재하는지도 다르다.

### `created`, `updated`, versioning

- 사실: Item/Collection/Catalog의 `created`, `updated`는 STAC metadata 생성/수정 시각이다. Asset/Link 안에서는 linked data의 생성/수정 시각을 의미한다. acquisition `datetime`이 아니다. 출처: https://github.com/radiantearth/stac-spec/blob/v1.1.0/commons/common-metadata.md
- 사실: Versioning Indicators extension은 `version`, `deprecated`, `experimental`과 version 관련 link relation을 정의하지만, static/dynamic catalog의 versioning best practice를 규정하지는 않는다. 출처: https://github.com/stac-extensions/version
- 사실: STAC API Transaction extension은 Item create, replace, update, delete와 ETag 기반 optimistic locking을 추가한다. 출처: https://github.com/stac-api-extensions/transaction

해석: `updated`, `version`, ETag, ingest metadata는 서로 다른 문제를 해결한다. 이들을 acquisition `datetime`이나 identity와 섞어 쓰면 안 된다.

## ADR 0002에서 봐야 할 점

- STAC core field와 physical column은 같은 말이 아니다.
- `id`와 `collection`은 Item Search와 identity 양쪽에서 중요하지만, `id` 단독은 global identity가 아니다.
- temporal design은 `datetime`, `start_datetime`, `end_datetime`, null semantics, interval overlap을 함께 다뤄야 한다.
- spatial design은 `geometry` exact predicate와 `bbox` prefilter/statistics를 분리해야 한다.
- Queryables는 promoted/materialized column 정책의 핵심 입력이 되어야 한다.
- residual `VARIANT`는 unknown extension, assets/links, foreign member, semantic round-trip을 위해 필요하다.
- exact byte-for-byte round-trip이 필요한지, semantic STAC round-trip이면 충분한지 명확히 해야 한다.

## 남은 질문

1. target STAC Item version은 v1.0.0, v1.1.0, mixed 중 무엇인가?
2. `geometry: null` Item에 대해 bbox search를 어떻게 처리할 것인가?
3. 3D bbox와 elevation semantics를 지원할 것인가, 2D로 제한할 것인가?
4. antimeridian-crossing bbox를 physical column과 query predicate에서 어떻게 표현할 것인가?
5. Queryables는 physical column, observed path, Collection metadata, static config 중 어디에서 생성할 것인가?
6. CQL2 support scope는 Basic만인지, spatial/temporal/array/property-property까지 포함하는지?
7. round-trip은 byte-for-byte, canonical JSON, semantic STAC equivalence 중 무엇인가?
8. `created`/`updated`는 source catalog의 authoritative sync key인가, 별도 operational metadata가 필요한가?
9. 실제 target catalog에서 어떤 extension field가 많이 등장하고 많이 검색되는가?

## 참고 자료

- STAC Item Specification v1.1.0: https://github.com/radiantearth/stac-spec/blob/v1.1.0/item-spec/item-spec.md
- STAC Item JSON Schema v1.1.0: https://schemas.stacspec.org/v1.1.0/item-spec/json-schema/item.json
- STAC Common Metadata v1.1.0: https://github.com/radiantearth/stac-spec/blob/v1.1.0/commons/common-metadata.md
- STAC API Item Search v1.0.0: https://github.com/radiantearth/stac-api-spec/blob/v1.0.0/item-search/README.md
- STAC API implementation recommendations v1.0.0: https://github.com/radiantearth/stac-api-spec/blob/v1.0.0/implementation.md
- OGC API - Features Part 1: https://docs.ogc.org/is/17-069r3/17-069r3.html
- RFC 7946 GeoJSON: https://www.rfc-editor.org/rfc/rfc7946
- STAC API Query Extension: https://github.com/stac-api-extensions/query
- STAC API Filter Extension: https://github.com/stac-api-extensions/filter
- STAC API Sort Extension: https://github.com/stac-api-extensions/sort
- STAC API Fields Extension: https://github.com/stac-api-extensions/fields
- STAC API Transaction Extension: https://github.com/stac-api-extensions/transaction
- STAC EO Extension: https://github.com/stac-extensions/eo
- STAC View Extension: https://github.com/stac-extensions/view
- STAC Projection Extension: https://github.com/stac-extensions/projection
- STAC SAR Extension: https://github.com/stac-extensions/sar
- STAC Satellite Extension: https://github.com/stac-extensions/sat
- STAC Product Extension: https://github.com/stac-extensions/product
- STAC Versioning Indicators Extension: https://github.com/stac-extensions/version
