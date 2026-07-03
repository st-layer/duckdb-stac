---
name: adr
description: ADR draft writing, existing ADR review, and ADR revision support for duckdb-stac. Use when asked to draft, review, revise, or update Architecture Decision Records in docs/adr, including Korean prompts such as "ADR 초안", "ADR 검토", "ADR 수정", or "아키텍처 결정 기록". Do not use for general brainstorming, external research, benchmark design, or implementation planning.
---

# ADR

Support ADR work for this repo: drafting new decisions, reviewing existing ADRs, and revising ADR prose after approval.

## Required Context

Before ADR work, read:

- `docs/project-identity.md`
- `docs/adr/README.md`
- Relevant existing `docs/adr/*.md`
- Relevant `docs/reference/*.md` when the decision depends on existing technical evidence

If evidence is missing, use `$research-note` first instead of guessing.

## Workflow

1. Confirm the request is ADR-worthy: a durable architecture decision with meaningful alternatives and tradeoffs. If not, say why and suggest a more suitable artifact.
2. Ground the draft or review in the required context and the project's identity.
3. For new ADRs, follow `docs/adr/README.md` for status, filename numbering, and section format.
4. Present the draft, review findings, or proposed revision in chat first.
5. Write or edit ADR files only after explicit user approval.

## ADR Expectations

- Cover one important decision.
- Include alternatives and tradeoffs unless the local ADR rules allow omission.
- Make the `## 결정` section short, explicit, and easy to find.
- Include consequences: benefits, costs, constraints, and follow-up impact.
- Check consistency with `docs/project-identity.md`.
- Do not bury unstable schema details, function signatures, SQL APIs, or reference material in ADRs unless the ADR explicitly decides them.

## Korean Prose

When writing or editing Korean prose documentation, apply repo-local `$humanize-korean` before finalizing. Do not alter code, SQL, API names, identifiers, file paths, or literal technical terms while doing so.
