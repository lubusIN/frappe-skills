---
name: code-review
description: >-
  Progressive code review for Frappe applications — three stages from quick
  audit to deep structural review to strict automated validation. Grounded
  in Frappe engineering principles and Lubus development standards across
  correctness, security, performance, and maintainability.
---

# Code Review

A progressive review system for Frappe applications. Three stages of increasing
depth, each designed to catch a different class of problem.

## Philosophy

Every review exists to protect four things, in this order of priority:

1. **Users** — their data, their trust, their experience
2. **Data integrity** — correctness of state across documents, ledgers, and linked records
3. **Future maintainers** — the developer who inherits this code in two years
4. **Application stability** — predictable behaviour under load, error, and edge conditions

Optimise for correctness first, then security, then maintainability, then
consistency, then predictability, then simplicity, then backward compatibility.

Root-cause fixes over workarounds. Every finding should explain *why* it
matters — what breaks, for whom, and under what conditions.

---

## Review Stages

### Stage 1 — Audit

A fast surface-level scan. The goal is to catch hygiene problems, structural
debt, and frontend inconsistencies before investing time in a deep review.

What to look for:

- Duplicate logic, dead code, unused imports and variables
- Commented-out code, debug statements, temporary files
- Stale tests and complexity hotspots
- Frontend hygiene (`frappe-ui` usage, component reuse, DOM depth)
- Tailwind discipline (class duplication, extraction opportunities)
- Dark mode and theme compatibility

→ Full guidance: [references/audit.md](references/audit.md)

---

### Stage 2 — Code Review

A thorough structural and security review. Work through these ten dimensions in
order — the sequence reflects consequence severity, not time spent.

| Priority | Dimension | Core question |
|----------|-----------|---------------|
| 1 | Correctness | Does this produce the right result in every case? |
| 2 | Security | Can this be exploited, bypassed, or leak data? |
| 3 | Performance | Will this remain fast at production scale? |
| 4 | Concurrency | Is this safe under parallel execution? |
| 5 | Readability | Can someone unfamiliar understand this quickly? |
| 6 | Architecture | Does this fit the system's structure and boundaries? |
| 7 | API design | Is this interface stable and backward-compatible? |
| 8 | Database integrity | Are schema changes, queries, and transactions safe? |
| 9 | Testing | Is this change adequately covered by tests? |
| 10 | Observability | Will operators know when this fails and why? |

Spend the most attention on the first two. Correctness and security problems —
especially exposed `@frappe.whitelist()` endpoints, IDORs, and permission
bypasses — are the most expensive to fix after they ship.

→ Full guidance: [references/code-review.md](references/code-review.md)  
→ Security deep-dive: [references/security-playbook.md](references/security-playbook.md) & [references/framework-guards.md](references/framework-guards.md)

---

### Stage 3 — Strict Validation

Run **only when explicitly requested**. This stage involves executing tooling
and running test suites — it is not part of the default review workflow.

What it covers:

- Static analysis (Ruff, pre-commit, Frappe Semgrep rules, scoped `pip-audit`)
- Compatibility validation (Python, Bench, Redis, MariaDB, Frappe versions)
- Infrastructure & CI review (`pyproject.toml`, `hooks.py`, `.github/workflows/`)
- Test execution (unit, integration, regression suites)

→ Full guidance: [references/automated-checks.md](references/automated-checks.md)

---

## Agent Behaviour

Follow these guidelines when executing a review:

1. **Choose the right scope:**
   - **Change Review (default):** For branch or PR reviews, compare the branch against its base (`git diff <base>...HEAD`) so committed changes are included; for local working-tree reviews, inspect `git status --short` **and** both staged (`git diff --cached`) and unstaged (`git diff`) changes, then read the contents of each relevant untracked file (do not treat these as alternatives). Restrict to user-named files only when the user explicitly scopes the review to specific files.
   - **Full Codebase Deep-Dive:** When asked to review an entire app, audit security, or inspect architecture, map the app structure first (`hooks.py`, `api/`, `doctype/`, `www/`, `patches.txt`, `pyproject.toml`, frontend routes) so you trace real entry points, permissions, and data flows across modules.
2. **Default to static analysis:** For generic requests like "audit", "review", or "check", perform **Stage 1** or **Stage 2** by reading code directly.
3. **Gate Stage 3:** Never run automated tools or test suites (Stage 3) unless explicitly requested (e.g., "run tests", "strict validation", or **Full Review (All Stages)**).
4. **Offer options when ambiguous:** If the user asks for "a review" without specifying depth, ask them to choose: Audit, Code Review, Strict Validation, or **Full Review (All Stages)**.
5. **Verify before reporting (zero hallucinations):**
   - Read the actual implementation and callers before flagging an issue.
   - For deep dives or large diffs, run a two-pass check: **Scan** for candidates, then **Verify** each candidate against the code to drop false positives.
   - Never cite unverified file paths, line numbers, symbol names, or unrun test results.
6. **Report like a senior reviewer (CodeRabbit style):**
   - Open with a concise **Walkthrough** (scope, entry points touched, overall risk).
   - Group findings by severity: **Critical**, **Major**, **Minor**, **Nitpick**.
   - For every finding, include: **Location** (`file:line`), **Issue & Impact** (what breaks or can be exploited), and **Suggested Fix** (concrete replacement code or diff).

---

## Quick Reference

→ [references/review-checklist.md](references/review-checklist.md) — condensed
checklist for rapid scanning during reviews.

## References

- [references/audit.md](references/audit.md) — Stage 1 audit criteria
- [references/code-review.md](references/code-review.md) — Stage 2 review dimensions
- [references/security-playbook.md](references/security-playbook.md) — Deep-dive security scopes and attack-surface mapping
- [references/framework-guards.md](references/framework-guards.md) — Frappe permission guards, bypasses, and refutation rules
- [references/automated-checks.md](references/automated-checks.md) — Stage 3 tooling, Semgrep rules, and CI workflows
- [references/review-checklist.md](references/review-checklist.md) — Quick-reference checklist
