# Item identity와 write semantics 정의

## 상태

채택됨

## 배경

이 ADR은 [STAC catalog database model 채택](./0001-catalog-database-model.md)과 [STAC metadata 저장에 VARIANT 사용](./0002-use-variant-for-stac-metadata.md)을 전제로 한다.

`duckdb-stac`은 STAC Item과 Collection을 DuckDB relation으로 저장하고 catalog operation으로 관리한다. 따라서 같은 Item이 무엇인지, 같은 Item이 다시 들어왔을 때 어떤 operation이 어떤 의미를 갖는지 명확해야 한다.

STAC Item의 `id`는 collection 안에서 unique한 값으로 쓰는 것이 일반적이다. Collection `version` 또는 Version extension의 Item `version`은 같은 logical dataset 또는 Item의 상태 변화를 표현할 수 있지만, 이를 identity에 포함하면 catalog operation, query, import/export semantics가 복잡해진다.

또한 STAC 데이터는 현실적으로 Item 파일만 먼저 수집되거나, Collection metadata가 나중에 들어오는 경우가 있다. Catalog는 이런 loose ingest workflow를 지원하면서도 Item identity는 안정적으로 유지해야 한다.

## 대안

### Strict Collection-first model

Collection row가 먼저 존재해야만 Item을 저장하는 방식이다. Collection-scoped validation, queryable 설정, storage layout은 단순해진다. 하지만 Item만 먼저 수집하는 workflow가 불편하고, 외부 STAC source의 순서나 완전성에 catalog ingest가 강하게 묶인다.

### Loose collection-string namespace model

Item의 `collection` 문자열은 필수로 요구하되, 해당 Collection row가 catalog에 먼저 존재할 필요는 없게 하는 방식이다. Item identity는 `(collection, id)`로 유지하면서도 Collection metadata가 아직 없는 orphan Item을 저장할 수 있다. 대신 Collection metadata가 필요한 validation이나 query behavior는 Collection row가 없는 상태를 처리해야 한다.

### Version-aware identity model

Collection 또는 Item `version`을 identity에 포함하는 방식이다. 같은 collection과 item id의 여러 version을 동시에 저장하고 질의하기 쉽다. 하지만 STAC의 기본 identity model과 다르게 동작하고, 같은 Item의 current state를 갱신하는 operation과 version archive를 구분하기 어려워진다.

### Full-history model

같은 identity의 모든 과거 상태를 기본 catalog에 보존하는 방식이다. 변경 이력과 time-travel query에는 유리하지만, current catalog operation이 복잡해지고 저장 비용이 커진다. History와 snapshot은 별도 기능으로 다루는 편이 기본 catalog model을 단순하게 유지한다.

## 결정

Collection identity는 `collection.id`로 정한다.

Item identity는 `(collection, id)`로 정한다. Item의 `collection` 문자열은 필수다. 단, 해당 값을 가진 Collection row가 catalog에 먼저 존재해야 하는 것은 아니다. Collection row가 없는 Item은 같은 collection 문자열 namespace 안에 저장되는 orphan Item으로 취급한다.

Collection `version` 및 Item `version` extension field는 identity 구성 요소가 아니다. Version은 metadata로 보존한다. 같은 identity가 다시 들어오면 같은 logical Collection 또는 Item의 current state에 대한 write operation으로 처리한다.

Collection row를 삭제해도 같은 collection 문자열을 가진 Item을 cascade delete하지 않는다. Item은 그대로 남고 orphan 상태가 될 수 있다.

Item ingest는 다음 세 가지 write semantics를 구분한다.

- `insert`: 새 Item을 생성한다. 같은 `(collection, id)`가 이미 있으면 실패한다.
- `ignore`: 새 Item을 생성한다. 같은 `(collection, id)`가 이미 있으면 기존 Item을 유지한다.
- `upsert`: Item이 없으면 생성하고, 있으면 같은 logical Item의 current state를 입력 Item 전체로 교체한다.

`upsert`는 full replacement다. 기존 `content`, geometry, temporal field, asset, link, extension metadata를 새 입력과 부분적으로 merge하지 않는다. 동일한 content가 다시 ingest되면 재수집 사실을 나타내는 ingest metadata를 갱신한다. Content 변경 여부는 canonical `item_hash` 같은 별도 값으로 판단한다.

기본 catalog는 current state만 저장한다. 같은 identity의 과거 Item 또는 Collection 상태를 보존하는 기능은 history 또는 snapshot 설계에서 별도로 다룬다.

## 결과

- Item identity는 `(collection, id)`로 안정적으로 유지된다.
- Collection metadata가 아직 없어도 Item을 ingest할 수 있으므로 loose import와 sync workflow를 지원할 수 있다.
- Collection row와 Item row 사이의 관계는 필수 foreign key가 아니다. Collection-scoped validation, queryable, export behavior는 orphan Item 상태를 고려해야 한다.
- Version extension의 `version`은 metadata로 남기므로 같은 Collection 또는 Item의 새 version ingest는 기본적으로 current state update로 처리된다.
- 여러 version을 동시에 보존하거나 과거 상태를 질의하려면 별도 history 또는 snapshot model이 필요하다.
- `insert`, `ignore`, `upsert`의 의미가 분리되므로 bulk ingest, idempotent ingest, sync operation을 명확하게 표현할 수 있다.
- `upsert`가 full replacement이므로 오래된 asset, link, property가 merge 과정에서 남는 문제를 피할 수 있다.

이 ADR은 정확한 table constraint, SQL function name, timestamp column name, `item_hash` 계산 방식, history table schema를 확정하지 않는다. 해당 내용은 catalog database architecture 또는 reference 문서에서 정의한다.
