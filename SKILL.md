---
name: pragmatic-review
description: "Assess code changes, compliance, or engineering choices with concrete evidence. 代码评审、规范统计、开发规范审查、工程判断。"
---

# Pragmatic Review

Evaluate the target changes or engineering question and return what is worth acting on, backed by concrete evidence. Choose your own analysis approach; repository rules and confirmed contracts define acceptance.

## Authority & Boundaries

- **Repository first**: Read applicable repository rules and confirmed contracts before judging compliance. If they are missing or incomplete, pause compliance conclusions and state the coverage gap rather than inventing defaults.
- **External side effects**: Real data, production environments, remote writes, or irreversible actions require explicit authorization and a defined scope.
- **Read-only & privacy**: Report findings by default; edit files only when asked. Never reproduce credentials, secrets, or sensitive business/personal data.

## Modes

- **Code Review** (default): Default scope is working-tree changes (staged, unstaged, and relevant untracked code) unless another range or file set is specified (an empty resolved scope is a valid result). Report actionable findings ordered by real impact, each with location, evidence, impact, and a practical fix (distinguishing newly introduced issues from pre-existing ones). When relevant to the diff, watch for contract/compatibility drift, data/SQL and permission safety, state/concurrency/failure boundaries, and concrete maintenance or performance cost—purely as optional reminders, not a checklist or prescribed design.
- **Standards Audit**: Uses the same default working-tree scope unless specified (an empty scope is valid). Inventory and classify issues without modifying code. Read [standards audit](references/standards-audit.md) for classification and counting definitions.
- **Engineering Guidance**: Assess an approach, root-cause diagnosis, or verification plan against codebase reality and evidence (evaluates the target system or question even in a clean working tree).

## Evidence & Guardrails

- **No speculation or padding**: Every finding requires concrete code, behavior, or maintenance-cost evidence. Do not report subjective style preferences or pad output to meet a count.
- **Verification honesty**: Scope runtime-verification claims to the environments and scenarios actually run, distinguishing passed, failed, skipped, unexecuted, and environment-mismatched, and state coverage limits or unverified claims clearly. For high-risk changes, verification sufficiency checks, or test-environment boundaries (e.g., mocks vs. real target dependencies), read [validation evidence](references/validation-evidence.md).
- **Output language**: Respond in the user's language (default Chinese), summarizing actual coverage and any remaining gaps.
