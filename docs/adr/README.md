# ADR 작성 규칙

이 디렉터리는 `duckdb-stac`의 중요한 architecture decision을 기록한다.

ADR은 현재 설계를 설명하는 문서가 아니라, 중요한 갈림길에서 어떤 결정을 했고 왜 그렇게 판단했는지 남기는 문서다. 현재 구조의 전체 그림은 `docs/design/`, 안정화된 schema와 API 참조는 `docs/reference/`에서 관리한다.

## 언제 작성하는가

다음 조건에 해당하면 ADR을 작성한다.

- 나중에 되돌리기 어려운 architecture decision
- 여러 대안이 있고 각 대안의 trade-off가 분명한 결정
- schema, storage model, catalog operation, query planning, compatibility에 영향을 주는 결정
- 시간이 지나면 "왜 이렇게 했는가?"를 다시 물을 가능성이 높은 결정

다음 내용은 ADR로 작성하지 않는다.

- 단순 구현 메모
- 임시 TODO
- 안정화된 schema나 function reference
- 이미 결정된 방향을 반복 설명하는 design 문서

## 파일명

ADR 파일명은 4자리 숫자 prefix와 `kebab-case` 제목을 함께 사용한다.

형식:

```text
NNNN-decision-title.md
```

예:

- `0001-catalog-database-model.md`
- `0002-use-variant-for-stac-metadata.md`

번호는 ADR 생성 순서를 나타낸다. 파일명은 결정 주제를 드러내야 한다. 날짜, 작성자 이름, 임시 상태를 파일명에 넣지 않는다.

새 ADR 번호는 기존 ADR 중 가장 큰 번호에 1을 더해 정한다. 기존 ADR 번호는 파일이 `대체됨` 또는 `폐기됨` 상태가 되어도 재사용하지 않는다.

## 상태

`## 상태` 섹션에는 다음 값 중 하나를 사용한다.

- `제안됨`: 아직 채택되지 않은 제안
- `채택됨`: 현재 프로젝트가 따르는 결정
- `대체됨`: 다른 ADR로 대체된 결정
- `폐기됨`: 더 이상 따르지 않기로 한 결정

`대체됨` 상태를 사용할 때는 새 ADR 링크를 함께 적는다. 기존 ADR은 삭제하지 않는다.

## 기본 포맷

ADR은 기본적으로 다음 섹션을 사용한다.

```md
# 제목

## 상태

채택됨

## 배경

이 결정을 해야 하는 이유와 문제 상황을 설명한다.

## 대안

검토한 선택지와 각 선택지의 장점, 비용, 한계를 설명한다.

## 결정

선택한 방향을 짧고 명확하게 쓴다.

## 결과

이 결정으로 생기는 영향, 장점, 비용, 후속 작업을 설명한다.
```

결정이 단순하고 대안 비교가 의미 없을 때만 `## 대안` 섹션을 생략할 수 있다. 단, schema, storage, operation, compatibility에 영향을 주는 결정에서는 대안을 생략하지 않는다.

## 작성 원칙

- 하나의 ADR은 하나의 중요한 결정을 다룬다.
- 결정 문장은 짧고 명확하게 쓴다.
- 대안은 단순 나열이 아니라 trade-off가 보이도록 쓴다.
- `docs/project-identity.md`의 목적, 목표, 정체성, 구현 철학과 충돌하지 않아야 한다.
- 상위 결정이 있으면 ADR 본문에서 링크로 연결한다.
- 하위 설계가 필요한 경우 ADR에서 세부 schema나 function signature를 억지로 확정하지 않는다.

## 가독성 원칙

ADR은 가독성 있게, 간결하게, 명확하게 작성한다.

- 배경은 결정에 필요한 맥락만 쓴다.
- 대안은 핵심 trade-off가 드러날 정도로만 설명한다.
- 결정 섹션은 짧고 단정적으로 쓴다.
- 결과 섹션은 장점, 비용, 후속 영향을 함께 쓴다.
- 긴 설명, 반복 설명, 구현 세부사항은 `docs/design/` 또는 `docs/reference/`로 옮긴다.
- 외부 사례는 결정 근거를 보강할 때만 사용하고, 사례 자체를 길게 설명하지 않는다.

## 용어와 문체

문서는 한국어로 작성한다.

다음과 같은 핵심 기술 용어는 영어로 유지한다.

- `extension`
- `relation`
- `schema`
- `operation`
- `storage profile`
- `queryable`
- `VARIANT`
- `physical column`
- `promoted column`

문체는 설명적이되, 결정 문서는 결론이 분명해야 한다. "추후 고민", "아마", "가능하면" 같은 표현은 미결 사항을 흐리게 만들 수 있으므로 ADR의 결정 섹션에서는 피한다.
