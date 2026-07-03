# STAC Item base physical schema 정의

## 상태

채택됨

## 배경

이 ADR은 [STAC catalog database model 채택](./0001-catalog-database-model.md), [STAC Item의 physical schema와 residual VARIANT 분리](./0002-use-variant-for-stac-metadata.md), [Item identity와 write semantics 정의](./0003-define-item-identity-and-write-semantics.md)를 전제로 한다.

ADR 0002는 Item relation에 `id`, `collection`, spatial search surface, temporal search surface, residual `content VARIANT`가 필요하다고 정했다. 다만 bbox 표현, temporal 표현, residual 내부 shape, hydrate/export 때의 source of truth는 남겨 두었다.

이 ADR은 STAC Item base physical schema의 최소 계약을 정한다. 여기서 base schema는 catalog-wide로 안정적으로 유지할 physical column 집합을 뜻한다. Collection-specific queryable, promoted column, index, partition, sort key, storage profile별 layout은 이 결정의 범위에 넣지 않는다.

STAC Item은 JSON object지만, DuckDB relation은 검색, pruning, identity, write semantics를 맡는 physical contract다. 따라서 STAC JSON의 field 이름과 physical column의 의미가 항상 1:1로 같지는 않다. 특히 temporal field는 STAC의 `properties.datetime`, `start_datetime`, `end_datetime`을 검색하기 쉬운 형태로 정규화해야 한다.

## 대안

### STAC Item shape를 그대로 physical column에 복사

`properties`, `assets`, `links`, `stac_extensions`, `bbox`, `datetime`, `start_datetime`, `end_datetime` 등을 STAC shape에 가깝게 각각 column으로 두는 방식이다. STAC JSON 구조가 schema에 직접 드러난다.

하지만 heterogeneous catalog에서는 column 수가 빠르게 늘고, source of truth 규칙도 복잡해진다. 자주 쓰이지 않는 long-tail metadata까지 base schema에 들어오면 schema evolution과 write path 비용도 커진다.

### Full raw Item을 content에 두고 physical column을 cache로 사용

입력 STAC Item 전체를 `content`에 보존하고, 검색용 physical column을 별도 cache처럼 두는 방식이다. 원본 보존 방식은 설명하기 쉽다.

하지만 physical column과 `content` 값이 어긋날 수 있다. `upsert`가 full replacement인 상황에서는 dehydrate/hydrate invariant와 conflict handling도 계속 필요하다. ADR 0002가 정한 residual `content` 방향과도 맞지 않는다.

### Geometry만 spatial surface로 사용

`geometry GEOMETRY`만 두고 bbox는 필요할 때 계산하는 방식이다. Schema는 작아진다.

다만 bbox는 STAC API의 기본 검색 표면이고, coarse spatial filter, Parquet statistics, GeoParquet covering과 잘 맞는다. Exact spatial predicate는 geometry가 맡더라도 bbox search surface는 따로 두는 편이 낫다.

### Temporal start/end와 range flag 사용

`temporal_start`, `temporal_end`, `datetime_is_range`처럼 완전히 정규화한 column을 두는 방식이다. Interval overlap predicate는 명확해진다.

하지만 `end_datetime IS NULL`만으로 point와 interval을 구분할 수 있다. 별도 flag는 중복 state를 만든다.

## 결정

Item base physical schema는 다음 logical column contract를 따른다.

```sql
id VARCHAR
collection VARCHAR
geometry GEOMETRY
bbox STRUCT(xmin DOUBLE, ymin DOUBLE, xmax DOUBLE, ymax DOUBLE)
datetime TIMESTAMPTZ
end_datetime TIMESTAMPTZ
content VARIANT
```

`id`와 `collection`은 ADR 0003의 Item identity `(collection, id)`를 구성한다. Item의 `collection` 문자열은 필수지만, 해당 Collection row가 먼저 있어야 하는 것은 아니다.

`geometry`는 STAC Item `geometry`에서 온 footprint다. 값은 STAC/RFC 7946의 longitude/latitude 좌표 의미를 따른다. `geometry: null` Item은 `geometry`와 `bbox`를 모두 `NULL`로 둔다.

`bbox`는 2D spatial search와 storage/export optimization을 위한 surface다. STAC top-level `bbox` 원문 저장소가 아니다. `bbox.xmin`, `bbox.ymin`, `bbox.xmax`, `bbox.ymax`는 Item footprint의 XY extent를 담는다. 3D bbox의 Z range, native CRS footprint, `proj:bbox`, `proj:geometry`는 base spatial search contract에 포함하지 않는다.

Exact spatial predicate는 `geometry`를 기준으로 한다. `bbox`는 coarse prefilter, statistics, GeoParquet covering에 쓰는 값이다. Apache Parquet의 native `GEOMETRY`/`GEOGRAPHY` logical type과 optional `geospatial_statistics`는 이 결정을 대체하지 않는다. 그 metadata는 writer와 reader 지원에 따라 달라진다.

Temporal surface는 pgSTAC과 비슷하게 `datetime`, `end_datetime` 두 column으로 둔다. `datetime`은 point Item의 time 또는 interval Item의 start time이다. `end_datetime`은 interval end time이며, point Item에서는 `NULL`이다.

Temporal search는 interval overlap으로 해석한다.

```sql
datetime <= query_end
AND coalesce(end_datetime, datetime) >= query_start
```

Hydrate/export 때 `end_datetime IS NULL`이면 `properties.datetime = datetime`으로 복원한다. `end_datetime IS NOT NULL`이면 `properties.datetime = NULL`, `properties.start_datetime = datetime`, `properties.end_datetime = end_datetime`으로 복원한다.

`content`는 단일 `VARIANT` residual이다. Full raw STAC Item의 중복 사본이 아니다. Physical column으로 승격한 STAC logical value는 canonical residual에서 제거한다.

`content`에는 다음 영역을 보존한다.

- `stac_version`
- `stac_extensions`
- temporal field를 제외한 `properties`
- `assets`
- `links`
- top-level foreign members

Physical column이 authoritative하다. `id`, `collection`, `geometry`, `bbox`, `datetime`, `end_datetime`은 hydrate/export 때 physical column 값을 사용한다. `content`는 그 밖의 STAC payload를 제공한다.

Operational metadata는 `content`에 넣지 않는다. `item_hash`, ingest timestamp, source URI, source ETag, validation status 같은 값은 별도 catalog metadata로 다룬다.

이 ADR은 SQL constraint, index, generated column, sort key, partition key, exact DDL, function signature를 정하지 않는다.

## 결과

- Item relation은 stable한 catalog-wide base schema를 갖는다.
- STAC API Item Search의 핵심 표면인 `ids`, `collections`, spatial, temporal search를 physical column으로 처리한다.
- `content`와 physical column의 source of truth가 갈라지지 않는다.
- Semantic STAC round-trip은 가능하지만 byte-for-byte original JSON preservation은 보장하지 않는다.
- 3D bbox, original datetime offset text, sub-microsecond precision 보존이 필요하면 별도 raw source 또는 audit representation을 설계해야 한다.
- `bbox STRUCT`는 schema 가독성과 GeoParquet covering path를 함께 만족한다. 다만 DuckDB native table에서 nested field predicate가 top-level scalar column과 항상 같은 최적화를 받는다고 가정하지 않는다.
- `datetime` column은 STAC `properties.datetime`의 단순 복사본이 아니다. Interval Item에서는 `start_datetime`이 들어간다. 이 의미는 schema reference와 query API에서 분명히 설명해야 한다.
- Promoted column과 queryable registry가 후속 설계로 필요하다. 자주 검색되는 residual path는 base schema가 아니라 promoted/materialized column, explicit Parquet shredding, view/macro 중 하나로 다룬다.
- Collection base schema는 별도 ADR에서 결정한다.
