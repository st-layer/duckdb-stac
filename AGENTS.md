When writing or editing Korean prose documentation, you must use the repo-local
`$humanize-korean` skill before finalizing the text. Apply this to Korean
documentation prose, not to code, SQL, API names, identifiers, file paths, or
literal technical terms unless the user explicitly asks.

Use the repo-local `$adr` skill for ADR drafts, reviews, and revisions under
`docs/adr`. Use the repo-local `$research-note` skill for primary-source
technical research that supports ADRs or `docs/reference` notes. If an ADR needs
evidence that is not already documented, use `$research-note` before `$adr`.
