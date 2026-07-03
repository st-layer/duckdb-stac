# STAC Item Schema 설계 기준

## 목적

이 문서는 [ADR 0002](../adr/0002-use-variant-for-stac-metadata.md)를 Item storage 방향, 즉 STAC Item core physical column과 residual `VARIANT` content 조합을 검토하기 위한 의사결정 기준이다. 최종 Item table schema가 아니라, 어떤 기준으로 physical column, residual content, promoted/materialized column을 나눌지 정리한다.

사실: STAC Item은 GeoJSON Feature에 STAC field와 foreign member를 더한 객체다. `type`, `stac_version`, `id`, `geometry`, non-null geometry일 때 `bbox`, `properties`, `links`, `assets` 등이 필요하며, `properties.datetime`은 required이지만 null일 수 있고 이 경우 interval fallback field가 필요하다. 출처: https://github.com/radiantearth/stac-spec/blob/master/item-spec/item-spec.md

사실: STAC은 flexible JSON object와 additional metadata를 허용하지만, cross-catalog search를 위해 common metadata와 extension field를 일관되게 사용하는 것을 권장한다. 출처: https://github.com/radiantearth/stac-spec/blob/master/item-spec/item-spec.md

해석: logical STAC Item contract와 physical storage/search contract를 분리해야 한다. 어떤 field가 STAC validity에 필요하다는 사실은 global physical column 필요성을 직접 의미하지 않는다. 반대로 STAC metadata가 아닌 operational field도 catalog operation 때문에 physical column일 수 있다.

## 의사결정 축

### Logical STAC contract vs physical storage/search contract

사실: STAC API Item Search의 core cross-collection search surface는 `bbox`, `datetime`, `intersects`, `ids`, `collections`다. sorting, field selection, property search는 extension으로 확장된다. 출처: https://github.com/radiantearth/stac-api-spec/blob/release/v1.0.0/item-search/README.md

해석: base physical schema는 우선 보장하려는 catalog/search contract를 지원해야 한다. extension/provider field는 valid STAC JSON에 나타난다는 이유만으로 global physical column이 되면 안 된다.

해석: hydration contract와 physical layout contract는 별도로 정의해야 한다. hydration contract는 저장된 column과 residual content로 유효한 STAC Item을 만들 수 있는지에 관한 문제다. physical layout contract는 identity, filter, pruning, SQL ergonomics, write semantics에 관한 문제다.

더 확인할 점: 내부 SQL contract가 STAC API search parameter만 mirror할 것인지, API보다 넓은 analytical column surface를 제공할 것인지 정해야 한다.

### Physical column promotion 기준

| 기준 | promotion을 지지하는 증거 | promotion에 반대하는 증거 |
| --- | --- | --- |
| Query frequency | expected STAC API filter, user SQL, dashboard, notebook, benchmark에 반복 등장한다. | 주로 display/export용이고 filter/join/order/group에는 드물게 쓰인다. |
| Selectivity | row, row group, file을 의미 있게 줄인다. DuckDB zonemap이나 Parquet statistics와 결합된다. | 대부분의 row를 선택하는 low-selectivity field다. |
| Type stability | collection/provider/version을 넘어 timestamp, numeric, boolean, enum-like string, geometry 등으로 안정적이다. | 같은 path의 type이 catalog마다 다르거나 array/object/scalar가 섞인다. |
| Constraint value | identity, `NOT NULL`, `UNIQUE`, primary key, check, write semantics에 참여한다. | preserve/audit해야 하는 descriptive metadata이고 invalid value도 보존해야 한다. |
| Join value | Collection, lineage, processing run, external lookup table과 stable join key다. | join이 드물거나 expression extraction으로 충분하다. |
| Ordering/clustering | load ordering, sort key, range query, pagination에 중요하다. | random/high-churn/sparse field라 ordering benefit이 낮다. |
| Partitioning | Parquet/lakehouse partition key로 적합한 low-to-moderate cardinality field다. | high-cardinality 또는 unstable field라 small file/metadata 문제가 생긴다. |
| Pushdown/projection | Parquet/DuckDB scan에서 해당 field만 읽거나 filter pushdown해야 한다. | residual `VARIANT` shredding, view, materialized projection으로 충분하다. |
| Ergonomics | 사용자에게 안정적인 SQL name과 BI compatibility가 필요하다. | ergonomics만으로 global schema가 넓어진다. view/macro가 더 낫다. |
| Write/update cost | ingest 시 값 derivation이 싸고 deterministic하다. | parsing, validation, normalization, backfill, migration 비용이 크다. |

해석: promotion은 되돌릴 수는 있어야 하지만 공짜가 아니다. promoted column마다 ingest derivation, replacement semantics, migration/backfill, residual과의 source of truth 규칙이 생긴다.

더 확인할 점: workload evidence가 없으면 non-identity, non-core search field를 global physical column으로 선언하지 않는 것이 안전하다.

### Global physical column vs collection-specific promoted column

사실: STAC GeoParquet은 대부분 Item field와 properties를 Parquet column으로 mapping하지만, homogeneous Item 집합, 보통 single collection 또는 유사한 collection 집합을 권장한다. heterogeneous collection을 섞으면 union schema가 넓어지고 null이 많아진다. 출처: https://radiantearth.github.io/stac-geoparquet-spec/latest/

해석: many-collection global Item table은 collection-scoped GeoParquet보다 global column 기준이 더 엄격해야 한다. global column은 catalog-wide contract, identity, common search, operational invariant에 한정하고, collection-specific high-value field는 별도 promoted/materialized layer가 더 적합할 수 있다.

더 확인할 점: collection-specific promoted field는 Collection metadata, internal config, profiling result, user DDL 중 무엇으로 선언하고 어떻게 refresh/backfill/drop할지 정해야 한다.

### Residual content shape

ADR 0002는 `content`를 full raw Item이 아니라 physical column으로 분해하지 않은 residual content라고 설명한다. 이 선택은 다음 대안과 비교해야 한다.

| 형태 | 장점 | 위험/검토 질문 |
| --- | --- | --- |
| full original Item residual | import preservation과 audit이 단순하다. raw text/JSON이면 원본 보존에 유리하다. | physical column과 중복된다. conflict/source of truth 규칙이 필요하다. `VARIANT`는 byte-for-byte JSON 보존이 아니다. |
| unpromoted residual only | promoted field 중복을 피한다. hydrate는 column + residual로 결정적이다. | exact JSON layout, whitespace, duplicate key, lexical number representation은 보존되지 않는다. promotion/demotion 시 residual migration이 필요하다. |
| structured subdocuments | `properties`, `assets`, `links`, `stac_extensions`, foreign member 경계가 명확하다. | column 수와 hydrate/dehydrate logic이 늘어난다. 이 ADR에서 내부 STAC shape를 과도하게 확정할 수 있다. |
| raw + residual hybrid | audit/exact preservation과 query/hydrate representation을 분리한다. | 저장/write 비용이 높고 export source of truth 규칙이 필요하다. |

사실: DuckDB `VARIANT`는 per-row type information을 가진 typed binary representation이고 Parquet read/write 및 shredding을 지원한다. 출처: https://duckdb.org/docs/current/sql/data_types/variant

해석: `VARIANT`는 residual representation 후보지만, exact round-trip, source of truth, promotion migration 문제를 자동으로 해결하지 않는다.

더 확인할 점: 프로젝트가 byte-for-byte source JSON 보존, logical JSON value 보존, STAC semantic equivalence 중 무엇을 요구하는지 정해야 한다.

### Duplication과 source of truth

physical column과 residual content에 같은 값이 존재할 수 있다면 규칙이 필요하다.

- column이 authoritative이고 hydrate 시 residual duplicate를 무시/덮어쓴다.
- residual이 authoritative이고 column은 derived cache다.
- 둘이 불일치하면 write를 reject한다.
- raw source는 audit용이고, query/export는 별도 canonical representation을 사용한다.

해석: ADR 0002의 residual-only approach는 promoted field의 duplicate state를 줄인다. 하지만 field promotion이 발생하면 data migration이 필요하다. residual path를 physical column으로 승격할 때 기존 row backfill과 residual removal/conflict 규칙을 정해야 한다.

사실: DuckDB는 `ALTER TABLE`로 column 추가, type 변경, primary key 추가, column drop 등을 지원한다. 출처: https://duckdb.org/docs/current/sql/statements/alter_table

더 확인할 점: migration 시 residual shape를 과거 형태로 유지할지, current canonical shape로 rewrite할지 정해야 한다.

### Exact round-trip vs semantic round-trip

사실: JSON object는 unordered collection이며, duplicate member name은 receiver별 동작이 달라질 수 있다. 출처: https://www.rfc-editor.org/rfc/rfc8259

해석: physical column + residual content로 hydrate한 Item은 semantic round-trip, 즉 같은 STAC 의미를 가진 valid Item을 만드는 것을 목표로 할 수 있다. exact round-trip을 주장하려면 raw bytes 또는 raw text representation을 별도로 보존해야 한다.

더 확인할 점: STAC JSON, ItemCollection, STAC API response, STAC GeoParquet export 각각이 semantic equivalence만 요구하는지, source preservation을 요구하는지 구분해야 한다.

### Operational metadata vs STAC metadata

해석: ingest timestamp, source URI, source ETag, source last-modified, import batch id, canonical item hash, validation status, orphan collection state, write operation metadata는 catalog fact다. STAC Item fact와 분리해야 한다.

해석: operational field는 hydrated STAC Item에 export되지 않더라도 physical column일 수 있다. 반대로 STAC field는 physical/search contract에 필요 없으면 residual에 남을 수 있다.

더 확인할 점: 어떤 operational field가 public SQL/API contract이고, 어떤 field가 internal implementation detail인지 정해야 한다.

### ADR 0003 identity와 constraint

사실: STAC Item spec은 Item `id`가 Collection 안에서 unique해야 한다고 설명하고, Collection identifier와 Item identifier 조합이 globally unique identifier가 될 수 있다고 말한다. 출처: https://github.com/radiantearth/stac-spec/blob/master/item-spec/item-spec.md

사실: [ADR 0003](../adr/0003-define-item-identity-and-write-semantics.md)은 Item identity를 `(collection, id)`로 정의하고, Item `collection` string을 필수로 요구하며, Collection row가 없어도 orphan Item을 허용한다. `upsert`는 partial merge가 아니라 full replacement다.

해석: `collection`과 `id`는 이 프로젝트에서 단순 STAC metadata가 아니라 identity/write-semantics column이다. physical representation이 필요할 가능성이 높다.

해석: ADR 0003이 orphan Item을 허용하므로, Collection table에 대한 mandatory foreign key는 loose ingest semantics와 충돌할 수 있다.

더 확인할 점: `(collection, id)`를 SQL primary key/unique constraint로 둘지, write function에서만 enforce할지 정해야 한다. DuckDB primary/unique constraint는 ART index와 load/update cost를 만든다. 출처: https://duckdb.org/docs/current/guides/performance/indexing, https://duckdb.org/docs/current/sql/constraints

### Write, update, ingest, schema evolution

사실: DuckDB ART index는 constraint checking을 지원하지만 indexed table change는 index maintenance 때문에 느려질 수 있다. 출처: https://duckdb.org/docs/current/guides/performance/indexing

해석: physical promotion은 read optimization이면서 동시에 ingest parsing, cast/normalization failure, constraint failure, update maintenance, backfill을 만든다. ADR 0003의 full replacement upsert에서는 promoted value를 매번 incoming Item에서 다시 계산해야 하고 이전 residual field가 남으면 안 된다.

더 확인할 점: main catalog를 online schema evolution으로 운영할지, rebuild 가능한 derived table/materialization을 둘지, immutable versioned export로 해결할지 정해야 한다.

## Candidate classification

| 분류 | 설명 | promotion 기준 |
| --- | --- | --- |
| Logical STAC required field | STAC Item validation/hydration에 필요한 field | 자동 physical 아님. identity/search/constraint/order/partition/pushdown/ergonomics가 있어야 함 |
| Global physical search column | catalog-wide로 안정적이고 자주 검색되는 field | 높은 기준. API/identity 근거 또는 workload evidence 필요 |
| Global operational column | item hash, ingest timestamp, source URI, validation status 등 | write/audit/sync/operation에 필요하면 physical 가능. hydrated STAC과 분리 |
| Collection-specific promoted column | 특정 collection/provider/extension family에 중요한 field | global보다 낮은 기준. 명시적 declaration과 refresh/backfill policy 필요 |
| Residual content | hydration/export에 필요한 unpromoted STAC field와 foreign member | long-tail, sparse, unstable, rarely queried metadata의 기본 위치 |
| Raw source/audit content | 원본 입력 bytes/text | exact round-trip, audit, legal provenance, diff workflow가 필요할 때만 |

## ADR 0002 review를 위한 falsification criteria

다음 증거가 나오면 현재 ADR 0002 방향을 수정하거나 구체화해야 한다.

- representative workload에서 residual field 다수가 frequent, selective, type-stable, cross-collection predicate로 나타난다.
- high-value predicate 대부분이 collection-specific이면 global wide schema는 여전히 부적절하지만, ADR 0002는 collection-specific promoted/materialized column을 first-class design으로 포함해야 한다.
- native DuckDB `VARIANT` path extraction이 요구 latency/pushdown을 만족하지 못하고, active storage profile에서 Parquet shredding도 적용되지 않는다.
- exact source JSON preservation이 요구된다면 residual `VARIANT`만으로는 부족하다.
- full original Item duplicate를 선택한다면 physical column과 residual 값의 conflict/source of truth 규칙이 필요하다.
- `(collection, id)` identity와 ADR 0003 write semantics를 proposed physical column으로 안정적으로 구현할 수 없다.
- promoted column derivation, constraint, index maintenance가 ingest/upsert workload를 지배한다.
- provider/extension metadata 때문에 global migration이 자주 필요하다.
- 사용자가 brittle residual path expression 없이는 expected STAC API/SQL workflow를 수행할 수 없다.
- column + residual hydration이 accepted input에 대해 valid STAC Item을 만들지 못한다.

## 남은 질문

1. target STAC API conformance class는 무엇인가?
2. expected SQL/API query shape와 predicate selectivity는 무엇인가?
3. physical constraint가 필요한 field는 무엇인가?
4. round-trip requirement는 byte-for-byte, canonical JSON, semantic STAC equivalence 중 무엇인가?
5. raw source content를 audit/provenance 용도로 별도 보존할 것인가?
6. primary storage profile은 native DuckDB, Parquet export, STAC GeoParquet mirror, lakehouse 중 무엇인가?
7. ingest ordering 또는 partitioning을 drive할 column은 무엇인가?
8. collection-specific promoted column은 어떻게 선언, refresh, expose, drop할 것인가?
9. promoted column migration은 existing residual content를 어떻게 backfill할 것인가?
10. `(collection, id)` identity는 SQL constraint, write function logic, 둘 다 중 무엇으로 enforce할 것인가?

## 참고 자료

- STAC Item Specification: https://github.com/radiantearth/stac-spec/blob/master/item-spec/item-spec.md
- STAC API Item Search Specification: https://github.com/radiantearth/stac-api-spec/blob/release/v1.0.0/item-search/README.md
- STAC GeoParquet Specification: https://radiantearth.github.io/stac-geoparquet-spec/latest/
- DuckDB VARIANT type: https://duckdb.org/docs/current/sql/data_types/variant
- DuckDB JSON type: https://duckdb.org/docs/current/data/json/json_type
- DuckDB STRUCT type: https://duckdb.org/docs/current/sql/data_types/struct
- DuckDB MAP type: https://duckdb.org/docs/current/sql/data_types/map
- DuckDB indexing performance guide: https://duckdb.org/docs/current/guides/performance/indexing
- DuckDB constraints: https://duckdb.org/docs/current/sql/constraints
- DuckDB Parquet overview: https://duckdb.org/docs/current/data/parquet/overview.html
- DuckDB Hive partitioning: https://duckdb.org/docs/current/data/partitioning/hive_partitioning.html
- DuckDB ALTER TABLE: https://duckdb.org/docs/current/sql/statements/alter_table
- RFC 8259 JSON: https://www.rfc-editor.org/rfc/rfc8259
- Local context: [ADR 0002](../adr/0002-use-variant-for-stac-metadata.md), [ADR 0003](../adr/0003-define-item-identity-and-write-semantics.md)
