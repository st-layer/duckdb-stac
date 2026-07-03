# 프로젝트 정체성

## 목적

STAC 메타데이터를 DuckDB 생태계 안에서 저장, 검색, 검증, 입출력하기 쉽게 만든다.

## 목표

- STAC Item과 Collection을 위한 검색 최적화 schema 제공
- STAC Item과 Collection의 적재, 갱신, 검색, 삭제를 위한 catalog operation 유틸리티 제공
- 검증, 정규화, 입출력, 변환, 메타데이터 점검을 위한 실용적인 STAC 유틸리티 제공
- DuckDB-Native Database와 DuckDB가 접근 가능한 외부 저장 시스템 지원 (GeoParquet, Iceberg, DuckLake 등)
- STAC JSON, ItemCollection, STAC API 응답, STAC GeoParquet 등 STAC 호환 포맷의 입출력 지원

## 정체성

`duckdb-stac`은 DuckDB를 STAC 카탈로그 데이터베이스로 사용할 수 있게 하는 extension이다.

이 프로젝트는 STAC 메타데이터를 DuckDB의 SQL, 공간 처리, 컬럼형 저장, 외부 저장소 연동 생태계 안에서 자연스럽게 다루는 데 집중한다.

핵심 정체성은 다음과 같다.

> STAC 카탈로그 데이터베이스로서의 DuckDB.

## 구현 철학

- DuckDB스럽게: STAC를 SQL, relation, columnar storage, extension 조합성 안에서 자연스럽게 다룬다.
- 단순하게: 복잡한 STAC 스키마와 카탈로그 운영은 내부에서 처리하고, 사용자는 명확한 인터페이스로 작업한다.
- 열려 있게: STAC 표준과 DuckDB 생태계의 저장소, 포맷, extension과 쉽게 연결되도록 만든다.

## 구현 범위

`duckdb-stac`은 STAC 메타데이터를 DuckDB 안에서 저장하고 검색 가능한 카탈로그로 다루는 것을 중심에 둔다. STAC JSON, STAC API, STAC GeoParquet, 외부 저장소와의 연결은 이 카탈로그를 채우고 내보내고 연동하기 위한 수단으로 본다.

이 프로젝트는 STAC 생태계와의 호환성을 중요하게 여기지만, 완전한 STAC API 서버, 래스터 처리 엔진, 독립적인 인메모리 객체 모델 라이브러리를 주된 결과물로 삼지는 않는다.
