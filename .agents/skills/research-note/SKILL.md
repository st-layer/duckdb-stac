---
name: research-note
description: >-
  Produce decision-support reference notes from primary sources for this repo. Use when Codex needs to research STAC, STAC API, STAC extensions, DuckDB, Parquet, GeoParquet, DuckLake, Iceberg, lakehouse metadata, pgSTAC, or existing STAC implementations for docs/reference notes or ADR support. Korean trigger phrases include "레퍼런스 노트", "근거 조사", "ADR 근거", and "기술 검토".
---

# Research Note

Create factual, source-backed reference notes that help this repo make later design decisions. Do not make the final architecture decision; gather confirmed facts, interpretations, risks, and open questions.

## Local Context First

Before external research, read:

1. `docs/project-identity.md`
2. Relevant existing `docs/reference/*.md`
3. Relevant `docs/adr/*.md` when the research supports or challenges an ADR

Use local docs to frame the question, avoid duplicating existing notes, and keep terminology consistent.

## Source Priority

Prioritize primary sources:

1. Official specifications and standards
2. Official product docs and release docs
3. Original GitHub repositories, tagged source, schemas, migrations, examples, and changelogs
4. Official issues, PRs, or design discussions when they are needed to confirm intent

Avoid relying on secondary summaries when primary sources are available. Secondary sources are acceptable for discovery only; verify claims against primary sources before including them.

## Workflow

1. Define the research question and repo decision it supports.
2. Read local context first.
3. Collect primary sources for the relevant domain: STAC, STAC API, STAC extensions, DuckDB, Parquet, GeoParquet, DuckLake/Iceberg/lakehouse metadata, pgSTAC, or existing STAC implementations.
4. Separate confirmed facts from interpretation. Attach a source URL, version, tag, or doc page to each fact when possible.
5. Call out uncertainty explicitly: version drift, implementation-specific behavior, unstable `main` branch evidence, or missing primary sources.
6. Present findings or a draft in chat first. Write or edit files only after the user approves the draft.
7. If writing or editing Korean prose documentation, apply the repo-local `$humanize-korean` skill before finalizing. Do not alter code, SQL, API names, identifiers, file paths, or literal technical terms unless the user explicitly asks.

## Output Shape

Match the current reference-note style unless the user requests another language or format. Existing docs are Korean; English section names are acceptable only if the repo later chooses English docs.

Default structure:

```markdown
# Title

## Purpose

Explain what decision or ADR this note supports and what it does not decide.

## Confirmed Facts

### Source Group Or Topic

- Fact: ...
- Fact: ...

Interpretation: ...

## What the ADR should watch

- ...

## Remaining Questions

1. ...

## References

- Primary source: URL
```

For Korean docs, use the equivalent current headings: `## 목적`, `## 확인한 사실`, source-grouped `### ...`, interpretation paragraphs, `## ADR ...에서 봐야 할 점`, `## 남은 질문`, and `## 참고 자료`.

## Exclusions

This skill is not for final ADR writing, general web browsing, benchmark design, or implementation planning. If the user asks for those, either use a more appropriate skill or keep this skill limited to the evidence-gathering note that informs the later work.
