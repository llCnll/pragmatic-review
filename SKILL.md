---
name: pragmatic-review
description: "Assess code changes, compliance, or engineering choices with concrete evidence. 代码评审、规范统计、开发规范审查、工程判断。"
---

# Pragmatic Review

Evaluate the target changes or engineering question and return what is worth acting on, backed by concrete evidence. Choose your own analysis approach; repository rules and confirmed contracts define acceptance.

## Authority & Boundaries

- **Repository rules & contracts**: Judge compliance against applicable repository rules and confirmed contracts. If coverage is missing, mark the gap instead of inventing defaults.
- **Read-only & privacy**: Report findings by default and edit files only when asked. Do not reproduce credentials, secrets, or sensitive business or personal data. Any real-data or remote-write verification still requires explicit authorization and scope.

## Modes

- **Code Review** (default): Default scope is working-tree changes (staged, unstaged, and relevant untracked code) unless another range or file set is specified (an empty resolved scope is a valid result). Report actionable findings ordered by real impact, each with location, evidence, impact, and a practical fix (distinguishing newly introduced issues from pre-existing ones).
- **Standards Audit**: Uses the same default working-tree scope unless specified (an empty scope is valid). Inventory and classify issues without modifying code. Read [standards audit](references/standards-audit.md) for classification and counting definitions.
- **Engineering Guidance**: When the user asks for an approach, root-cause diagnosis, or verification plan, assess it against repository reality and evidence even when the working tree is clean.

## Evidence & Guardrails

- **No speculation or padding**: Every finding requires concrete code, behavior, or maintenance-cost evidence. Do not report subjective style preferences or pad output to meet a count.
- **Verification honesty**: Report only the statuses and coverage actually observed, including environment mismatches and unverified claims. For high-risk changes, verification sufficiency checks, or test-environment boundaries (e.g., mocks vs. real target dependencies), read [validation evidence](references/validation-evidence.md).
