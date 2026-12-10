---
name: pragmatic-review
description: Review code changes against repository rules and confirmed contracts, audit development-standard compliance, or assess engineering decisions with evidence. 代码评审、开发规范审查、工程判断。
---

# Pragmatic Review

Assess the selected changes or engineering question and return what is worth acting on, with evidence. Repository rules and confirmed contracts define acceptance; general quality criteria and patterns are options whose applicability the evidence must support.

## Authority and boundaries

- User instructions and repository rules take precedence. Before assessing, locate the repository's rule entry points (AGENTS.md, standards and spec indexes) and read the sections that apply. If they are unavailable, pause repository-compliance conclusions and state the resulting coverage limit; do not substitute general patterns for repository acceptance. Code and runtime results are current facts.
- Every finding needs a concrete path, behavior, or cost. Do not report speculative style preferences or invent requirements absent from the repository or confirmed scope. When checking a fix, verify the reported cause and trigger evidence.
- A category names the issue's nature; severity follows actual impact, likelihood, and available safeguards. Honor repository severity definitions when present. Report only findings worth acting on; a requested count is an output cap, not a quota.
- Scope defaults to working-tree changes (staged, unstaged, and relevant untracked code) in review and audit modes alike. Honor an explicitly requested staged set, revision range, files, or code set; an empty resolved set is a valid result.
- Produce findings by default; change files only on explicit request. Never reproduce credentials, secrets, personal data, or unpublished business data in findings or examples—cite location and characteristics instead.
- Output in the user's language, defaulting to Chinese. State coverage, observed results, and unresolved checks honestly.
- This skill owns general review, quality, and technical validation guidance. Project rules stay in the repository; API documentation belongs to `$api-doc-standard`. If a specialist skill is unavailable, follow repository rules and state what remains uncovered.

## Modes

- **Code review** (default): actionable findings ranked by impact, then maintenance cost, each with location, evidence, impact, and a practical fix.
- **Standards audit**: coverage, classification, and counts at the requested granularity; stays an inventory, adding fixes only when asked.
- **Engineering guidance**: assess an approach, diagnosis, or validation plan without changing files.

## Routes

Read only what the mode and task need. Relative links resolve within this skill.

| Need | Read |
| --- | --- |
| Code review: scope, severity, output, lenses, evidence filter | [review method](references/review-method.md) |
| Standards audit or organize supplied review results | [standards audit](references/standards-audit.md) |
| Engineering judgment, diagnosis, implementation quality | [engineering baseline](references/engineering-guidelines.md) |
| Risk levels, minimum evidence, environment boundaries | [validation evidence](references/validation-evidence.md) |
| Database migration, batch repair, or script safety | [database change](references/patterns/database-change-patterns.md), [validation evidence](references/validation-evidence.md) |
| A design choice the repository does not already govern | [pattern index](references/patterns/index.md) |
