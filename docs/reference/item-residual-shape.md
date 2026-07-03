# STAC Item residual shape 검토

## 목적

이 문서는 ADR 0004에서 Item base physical schema를 결정할 때 필요한 근거를 정리한다. 핵심 질문은 physical column으로 승격하지 않은 STAC Item metadata를 단일 `content VARIANT`에 둘지, 아니면 `properties`, `assets`, `links`, `stac_extensions`, `foreign_members` 같은 STAC 영역별 column으로 나눌지이다.

최종 schema를 결정하는 문서는 아니다.

## 확인한 사실

### STAC Item logical shape

- 사실: STAC Item은 GeoJSON `Feature`에 STAC field와 foreign member를 더한 JSON object다. 필수 top-level field로는 `type`, `stac_version`, `id`, `geometry`, `properties`, `links`, `assets`가 있다. 출처: STAC Item Specification v1.1.0, STAC Item JSON Schema v1.1.0.
- 사실: `properties`는 Item metadata object이며 `datetime`은 필수지만 `null`일 수 있다. `datetime`이 `null`이면 `start_datetime`과 `end_datetime`이 필요하다. 출처: STAC Item Specification v1.1.0, STAC Common Metadata v1.1.0.
- 사실: Common Metadata field는 Item `properties`뿐 아니라 Asset 등에도 나타날 수 있고 위치에 따라 의미가 달라질 수 있다. 출처: STAC Common Metadata v1.1.0.
- 사실: `assets`는 asset key에서 Asset Object로 가는 map이며 각 Asset Object는 최소한 `href`를 가진다. Asset-level metadata는 Item-level metadata를 asset별로 구체화하거나 override할 수 있다. 출처: STAC Assets v1.1.0.
- 사실: GeoJSON foreign member와 JSON object member order, whitespace는 semantic round-trip과 byte-for-byte preservation을 가르는 기준이 된다. 출처: RFC 7946.

해석: STAC Item의 논리 구조는 `properties`, `assets`, `links`, `stac_extensions`, top-level foreign member 사이에 분명한 의미 경계를 둔다. 같은 Common Metadata field라도 Item `properties`와 Asset 내부에서는 의미가 달라질 수 있다. Split residual은 이 경계를 physical schema에 직접 드러낸다. 반대로 STAC specification은 특정 physical storage shape를 요구하지 않는다.

### DuckDB type and storage behavior

- 사실: `VARIANT`는 DuckDB 1.5 current 문서에 있는 type이다. DuckDB 1.4 LTS type 목록에는 아직 나타나지 않는다. 출처: DuckDB Data Types 1.5 current, 1.4 LTS.
- 사실: `VARIANT`는 row마다 type 정보를 담는 typed binary representation이다. DuckDB 문서는 이를 JSON text보다 semi-structured data에 적합한 형식으로 설명한다. 출처: DuckDB `VARIANT` docs.
- 사실: `VARIANT` 내부 field는 dot notation이나 `variant_extract`로 접근할 수 있다. 다만 DuckDB 문서는 `VARIANT` 내부 path별 zonemap, statistics, ART index scan, projection pruning을 보장하지 않는다.
- 사실: `STRUCT`는 모든 row가 같은 key layout을 가져야 한다. `LIST`는 element type이 같아야 하고 `MAP`은 key/value type이 각각 하나여야 한다. STAC metadata처럼 collection/provider마다 구조가 크게 다른 데이터에는 제약이 된다.
- 사실: DuckDB 문서는 Parquet scan의 projection/filter pushdown을 설명한다. DuckDB는 Parquet `VARIANT` read/write/shredding도 지원한다. Auto-shredding은 첫 row group 구조에 의존할 수 있다.

해석: 단일 `content VARIANT`는 row마다 다른 구조와 type을 담기 쉽다. `properties`, `assets`, `links`, `stac_extensions`, `foreign_members`로 나누면 top-level column 경계가 생겨 area-level projection에는 도움이 된다. 그러나 split column이 각각 `VARIANT`라면 내부 path는 여전히 semi-structured value 안에 있다. Split residual은 자주 쓰는 path를 typed physical column으로 승격한 것과 같지는 않다.

### Parquet and GeoParquet

- 사실: Parquet는 column chunk와 statistics를 기반으로 projection과 pruning을 수행한다. Nested structure도 leaf column path를 만들 수 있지만 nested predicate/projection pushdown은 reader 구현에 좌우된다. 출처: Apache Parquet format docs.
- 사실: Parquet `VARIANT` shredding은 특정 path를 typed Parquet column으로 노출해 statistics와 partial projection을 가능하게 한다. 그러나 shredding schema 충돌과 schema 관리 비용이 있다. 출처: Apache Parquet Variant Encoding/Shredding.
- 사실: 현재 Apache Parquet format은 `GEOMETRY`와 `GEOGRAPHY` logical type을 정의한다. 두 type 모두 WKB를 담는 `BYTE_ARRAY` primitive를 annotate한다. `GEOMETRY`는 planar/linear edge, `GEOGRAPHY`는 non-planar edge interpolation algorithm과 geographic CRS 제약을 둔다. 출처: Apache Parquet Logical Types, Apache Parquet Geospatial Type.
- 사실: `GEOMETRY`와 `GEOGRAPHY`의 sort order는 undefined다. writer는 일반 Parquet min/max statistics를 쓰지 않아야 하며, reader는 그런 statistics를 발견하더라도 무시해야 한다. 대신 `ColumnMetaData`의 optional `geospatial_statistics`에 `bbox`와 `geospatial_types`를 둘 수 있다. 출처: Apache Parquet Logical Types, Apache Parquet Thrift definition.
- 사실: Apache Parquet geospatial `bbox` statistics는 X/Y coordinate range를 담고, Z/M range는 선택 사항이다. X range는 antimeridian을 crossing할 때 `xmin > xmax`가 될 수 있다. 출처: Apache Parquet Geospatial Type.
- 사실: GeoParquet v1.1.0은 geometry column을 Parquet schema root에 둔다고 정한다. `covering`의 bbox encoding은 per-row bounding box를 담는 root-level group field의 Parquet schema path를 가리킨다. GeoParquet은 row group/page index bounding box summary statistics로 coarse spatial filtering을 할 수 있다고 설명하지만, 이 방법은 antimeridian-crossing geometry에는 적용되지 않는다. 출처: GeoParquet v1.1.0.
- 사실: STAC GeoParquet은 STAC `properties`를 top-level Parquet field로 끌어올리는 형태를 기대한다. 단순히 `properties VARIANT` column을 둔다고 STAC GeoParquet 호환 schema가 되지는 않는다.
- 사실: STAC GeoParquet은 homogeneous Item 집합을 권장한다. 여러 collection을 섞으면 schema가 넓어지고 sparse field가 늘어난다.

해석: GeoParquet/STAC GeoParquet compatibility는 residual shape만으로 해결되지 않는다. `geometry`, GeoParquet bbox covering, Apache Parquet native geospatial logical type/statistics는 서로 다른 surface다. Parquet native `GEOMETRY`/`GEOGRAPHY`는 WKB column에 logical annotation과 optional column-chunk geospatial statistics를 붙이는 방식이다. GeoParquet covering은 per-row numeric bbox column을 metadata로 연결해 일반 Parquet statistics/page index를 활용하게 하는 방식이다. Apache Parquet geospatial statistics는 optional metadata이므로 writer가 항상 채운다고 볼 수 없고, DuckDB reader가 이를 spatial predicate pushdown에 쓰는지도 이 문서에서 검증하지 않았다. ADR에서는 implementation-dependent로 둔다. STAC GeoParquet property mapping은 내부 catalog base schema보다 export projection 또는 materialized mirror의 문제에 가깝다.

### pgSTAC evidence

- 사실: pgSTAC v0.9.11의 `items` table은 `id`, `geometry`, `collection`, `datetime`, `end_datetime`, `content JSONB`, `private JSONB`를 둔다. `content`는 full raw Item이 아니라 `content_slim`을 거친 residual에 가깝다.
- 사실: v0.9.11의 queryable resolution은 core field를 physical column으로 처리하고 `properties`, `assets`, `links`, `stac_version`, `stac_extensions`는 `content` 내부 path로 해석한다.
- 사실: pgSTAC `main` branch는 `stac_version`, `stac_extensions`, `bbox`, `links`, `assets`, `properties`, `extra`, promoted property columns 등 split/promoted model을 더 적극적으로 쓴다. 다만 `main` branch evidence는 unreleased일 수 있다.
- 사실: pgSTAC promoted fields 문서는 promotion을 correctness requirement가 아니라 performance optimization으로 설명한다. Promotion은 migration, backfill, hydrate/dehydrate 동기화 비용을 만든다.

해석: pgSTAC v0.9.11은 `core physical column + single residual content JSONB`의 안정 릴리스 선례다. 다만 그 `content`도 full raw Item이 아니라 STAC-area boundary를 내부에 유지하는 slim residual에 가깝다. pgSTAC `main`은 split/promoted model이 구현 가능하다는 신호를 주지만 동시에 schema, ingest, hydrate, queryable registry를 함께 바꿔야 하는 비용도 보여준다.

## ADR 0004에서 봐야 할 점

- `content`를 단일 residual로 두려면 내부 canonical shape 정의가 필요하다.
- Split residual을 택할 때는 `properties`, `assets`, `links`, `stac_extensions`, `foreign_members` 각각의 source of truth와 hydrate/dehydrate 규칙이 필요하다.
- `foreign_members`의 의미를 top-level unknown member와 residual catch-all 중 어디에 둘지 명확히 정한다.
- Split `VARIANT`의 성능상 이득은 area-level projection으로 한정해 설명한다.
- Hot query path는 residual shape가 아니라 promoted/materialized column 또는 explicit shredding 정책에서 다룬다.
- DuckDB 최소 target version이 1.5 이상인지 확인이 필요하다. `VARIANT` 전제는 1.5 current 문서에 의존한다.
- Parquet spatial 최적화는 Apache Parquet `GEOMETRY`/`GEOGRAPHY` logical type, optional `geospatial_statistics`, GeoParquet bbox covering, DuckDB reader 지원 여부를 분리해 판단한다.
- STAC GeoParquet export schema와 내부 catalog schema를 동일한 것으로 볼지, 분리할지 결정이 필요하다.

## 남은 질문

1. Round-trip 목표는 semantic STAC equivalence인가, canonical JSON인가, 원본 bytes 보존인가?
2. 실제 workload에서 `properties`, `assets`, `links` 중 area-level projection 이점이 큰 영역은 무엇인가?
3. `stac_extensions`는 query/filter 대상인가, validation/hydration metadata인가?
4. 자주 검색되는 residual path는 promoted column으로 올릴 것인가, Parquet shredding으로 노출할 것인가?
5. `assets`와 `links`는 `VARIANT`로 보존할지, typed nested structure로 둘지, export-time transform으로 처리할지?

## 참고 자료

- STAC Item Specification v1.1.0: https://raw.githubusercontent.com/radiantearth/stac-spec/v1.1.0/item-spec/item-spec.md
- STAC Item JSON Schema v1.1.0: https://raw.githubusercontent.com/radiantearth/stac-spec/v1.1.0/item-spec/json-schema/item.json
- STAC Common Metadata v1.1.0: https://raw.githubusercontent.com/radiantearth/stac-spec/v1.1.0/commons/common-metadata.md
- STAC Assets v1.1.0: https://raw.githubusercontent.com/radiantearth/stac-spec/v1.1.0/commons/assets.md
- RFC 7946 GeoJSON: https://www.rfc-editor.org/rfc/rfc7946.txt
- DuckDB `VARIANT`: https://duckdb.org/docs/current/sql/data_types/variant
- DuckDB Data Types 1.4 LTS: https://duckdb.org/docs/lts/sql/data_types/overview
- DuckDB Parquet: https://duckdb.org/docs/current/data/parquet/overview
- Apache Parquet Logical Types: https://parquet.apache.org/docs/file-format/types/logicaltypes/
- Apache Parquet Geospatial Type: https://parquet.apache.org/docs/file-format/types/geospatial/
- Apache Parquet Thrift definition: https://github.com/apache/parquet-format/blob/master/src/main/thrift/parquet.thrift
- Apache Parquet Variant Encoding: https://parquet.apache.org/docs/file-format/types/variantencoding/
- Apache Parquet Variant Shredding: https://parquet.apache.org/docs/file-format/types/variantshredding/
- GeoParquet v1.1.0: https://geoparquet.org/releases/v1.1.0/
- STAC GeoParquet: https://radiantearth.github.io/stac-geoparquet-spec/latest/
- pgSTAC v0.9.11 item SQL: https://raw.githubusercontent.com/stac-utils/pgstac/v0.9.11/src/pgstac/sql/003a_items.sql
- pgSTAC v0.9.11 queryables SQL: https://raw.githubusercontent.com/stac-utils/pgstac/v0.9.11/src/pgstac/sql/002a_queryables.sql
- pgSTAC main item SQL: https://raw.githubusercontent.com/stac-utils/pgstac/main/src/pgstac/sql/003a_items.sql
- pgSTAC main queryables SQL: https://raw.githubusercontent.com/stac-utils/pgstac/main/src/pgstac/sql/002a_queryables.sql
- pgSTAC promoted fields: https://stac-utils.github.io/pgstac/promoted-fields/
