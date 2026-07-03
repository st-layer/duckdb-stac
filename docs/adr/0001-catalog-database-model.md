# STAC catalog database model 채택

## 상태

채택됨

## 배경

프로젝트의 핵심 정체성은 STAC 카탈로그 데이터베이스로서의 DuckDB다. 따라서 이 extension은 STAC 파일 IO helper가 아니라, STAC Item과 Collection을 DuckDB 안에서 저장, 검색, 검증, 입출력할 수 있는 metadata database model을 제공해야 한다.

STAC Item은 공간, 시간, collection, asset, link, extension metadata를 포함한다. 사용자는 이를 bbox, geometry, datetime, collection, provider-specific queryable 조건으로 반복 검색한다. 이 작업을 원본 JSON 파싱과 ad hoc SQL에 맡기면 schema, indexing, round-trip metadata 보존을 사용자가 직접 책임져야 한다.

따라서 STAC Item과 Collection을 DuckDB relation으로 관리하고, 그 relation 위에서 동작하는 catalog operation을 제공하는 모델이 필요하다.

## 대안

### 파일 및 IO 유틸리티 중심 모델

STAC JSON, ItemCollection, STAC API 응답, STAC GeoParquet 입출력을 중심에 두는 방식이다. 구현 범위는 작지만, DuckDB 안에서 운영되는 catalog database model을 제공하지 못한다.
예시: pystac, rustac

### DuckDB backend-only 모델

DuckDB를 STAC catalog의 저장 및 검색 backend로만 사용하는 방식이다. 초기 구현은 빠를 수 있지만, STAC의 논리 구조와 운영 방식이 extension 바깥에 남는다. 결과적으로 extension은 storage adapter 또는 query helper에 가까워진다.


### Relation 및 catalog operation 기반 모델

STAC Item과 Collection을 DuckDB relation으로 관리하고, 그 위에서 STAC-aware catalog operation을 제공하는 방식이다. schema, validation, import/export, queryable 관리, storage profile을 하나의 model 아래에서 설계할 수 있다. 대신 extension이 책임지는 범위는 넓어진다.
예시: pgstac

## 결정

STAC Item과 Collection은 원본 JSON 파일 묶음이 아니라, DuckDB relation과 catalog operation으로 관리되는 STAC metadata database model로 다룬다.

이 결정은 개별 table schema, SQL function signature, storage backend 구현을 즉시 확정하지 않는다. 다만 이후 설계는 다음 전제를 따라야 한다.

- STAC Item과 Collection은 DuckDB에서 질의 가능한 relation으로 저장한다. (JSON으로 한 행에 전부 저장하지 않음)
- 자주 검색되는 STAC field는 검색 최적화 schema 안에서 명시적으로 다룬다.
- STAC 원본을 복원할 수 있도록 metadata를 보존한다.
- 적재, 갱신, 검색, 삭제, 검증, 입출력은 STAC 의미론을 이해하는 catalog operation으로 제공한다.
- DuckDB-native database와 DuckDB가 접근 가능한 외부 저장 시스템은 같은 논리 catalog model 아래에서 다룬다.

## 결과

- 검색 최적화 schema가 필요하다. STAC Item을 단일 JSON 또는 `VARIANT` 값으로만 저장하는 방식은 이 결정과 맞지 않는다.
- Catalog operation은 extension의 핵심 인터페이스가 된다. 적재, 갱신, 검색, 삭제, 검증, 입출력은 STAC 구조를 이해해야 한다.
- Storage profile은 논리 model 아래에 둔다. DuckDB-native table, Parquet, DuckLake, Iceberg, 외부 database는 같은 catalog relation과 operation을 통해 접근할 수 있어야 한다.
- 구현 범위는 단순 포맷 변환보다 넓어진다. 대신 사용자는 DuckDB 안에서 STAC metadata를 일관된 catalog database로 다룰 수 있다.
