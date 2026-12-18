# Review Checklist

A condensed reference for use during reviews. Check the items relevant to
your current review stage.

---

## Stage 1 — Audit

### Code hygiene
- [ ] No duplicate logic across modules
- [ ] No dead code (unreachable branches, uncalled functions)
- [ ] No unused imports or variables
- [ ] No commented-out code blocks
- [ ] No debug statements (`print`, `console.log`, `debugger`, `breakpoint`)
- [ ] No temporary or scratch files in the repository
- [ ] No untracked TODOs/FIXMEs (create issues instead)

### Complexity
- [ ] No functions exceeding 10 branches of cyclomatic complexity
- [ ] No oversized modules handling too many concerns
- [ ] No pass-through wrappers adding indirection without domain value

### Frontend
- [ ] frappe-ui components used for standard interface elements
- [ ] Repeated UI patterns extracted into shared components
- [ ] Semantic tokens used instead of hardcoded values
- [ ] No inaccessible interactive elements (such as clickable `<div>`s instead of `<Button>` or accessible native `<button>`s)
- [ ] No deeply nested DOM structures
- [ ] No inline styling in templates

### Tailwind
- [ ] No duplicated utility class combinations
- [ ] Consistent spacing scale across elements
- [ ] Class strings remain readable (consider extraction if 15+ utilities)

### Dark mode
- [ ] All colours reference semantic tokens
- [ ] Focus indicators visible in both themes
- [ ] Hover effects maintain contrast in both themes
- [ ] Text meets WCAG AA contrast ratio (4.5:1 minimum)
- [ ] No raw hex values in templates or stylesheets

---

## Stage 2 — Code Review

### Correctness
- [ ] Invariants are explicitly enforced
- [ ] Transaction boundaries are correct (no stray commits or rollbacks)
- [ ] Edge cases handled (empty inputs, None values, boundary conditions)
- [ ] No mutable default arguments
- [ ] No list/dict mutation during iteration
- [ ] Return shapes are consistent and documented
- [ ] Backward compatibility preserved

### Security
- [ ] Every `@frappe.whitelist()` endpoint enforces auth, roles, and record permissions (no IDOR)
- [ ] `/api/resource/<DocType>` cannot bypass `services/` auth (checks live in controller hooks or DocPerms restricted)
- [ ] No `frappe.get_all()` / `db.get_value()` data leaks in whitelisted APIs (use `get_list` + `permission_query_conditions` enforcing every applicable custom `has_permission` rule for non-shared records or an extra check; whenever a custom rule denies a shared record, enforce the denial with an explicit filter or another effective restriction. If enforcing it through share management, revoke existing shares and block future shares that would violate the rule.)
- [ ] `ignore_permissions=True` / `ignore_mandatory=True` guarded by server-side authorization
- [ ] `allow_guest=True`, `www/` routes, and `login_as()` flows validated, 2FA-safe, rate-limited, and leak-free
- [ ] State-changing `@frappe.whitelist()` endpoints enforce `POST` (`methods=["POST"]`, plus in-method HTTP check on v15 controller methods); no CSRF bypasses
- [ ] Webhooks verify HMAC with `hmac.compare_digest`; outbound HTTP blocks SSRF (private/link-local IPs)
- [ ] `File` attachments validate source ownership and `is_private` (no `attached_to_*` hijacking)
- [ ] No `Custom DocPerm` / installer grants on sensitive core DocTypes (`Email Template`, `Email Account`, `Property Setter`)
- [ ] Tree/folder moves check target parent permissions; unshare/revocation invalidates active links/tokens
- [ ] No string-interpolated SQL (use `frappe.qb` or parameterised queries)
- [ ] Input types validated with `isinstance()` at trust boundaries (no ORM filter injection)
- [ ] No `eval`/`exec` usage; file paths validated against traversal
- [ ] Secrets and tokens stored hashed or in `Password` fields, never plain `Data` or hardcoded

### Performance
- [ ] No database calls inside loops (N+1 query pattern)
- [ ] Unbounded scans are bounded or paginated
- [ ] Missing indexes flagged for filtered/joined columns
- [ ] Expensive operations deferred to background jobs where appropriate
- [ ] Read operations target < 1s, write operations target < 5s

### Concurrency
- [ ] No check-then-act patterns without locking
- [ ] Background jobs from doc hooks use `enqueue_after_commit=True`
- [ ] No `frappe.cache().flushall()` or direct `frappe.db` proxy reassignment
- [ ] Shared mutable state protected or eliminated
- [ ] Uniqueness constraints enforced at database level

### Readability
- [ ] Functions are focused and reasonably sized
- [ ] Nesting depth is shallow (guard clauses used)
- [ ] Naming is consistent with existing codebase conventions
- [ ] Type annotations present on function signatures

### Architecture
- [ ] Component boundaries respected
- [ ] No monkey-patching of framework internals
- [ ] Hook-based integration preferred over direct modification

### API design
- [ ] No breaking changes to existing interfaces
- [ ] New parameters added as keyword arguments with defaults
- [ ] Deprecations communicated clearly

### Database integrity
- [ ] Migrations and patches are idempotent
- [ ] Indexes committed in code (not applied ad-hoc)
- [ ] No `db.delete` or `set_value` with empty/None filters
- [ ] `get_single_value`/`set_single_value` used for Singles

### Testing
- [ ] Bug fixes include regression tests
- [ ] Tests are deterministic (no reliance on execution order or wall clock)
- [ ] Test data cleaned up properly

### Observability
- [ ] Errors include context (what happened, who was affected, what changed)
- [ ] Exception chains preserved (`raise ... from e`)
- [ ] Log levels appropriate (not everything is `ERROR`)

---

## Stage 3 — Strict Validation

### Static analysis
- [ ] Ruff passes with no errors (`ruff check .` & `ruff format --check .`)
- [ ] Pre-commit hooks pass on all files
- [ ] Frappe Semgrep rules (`frappe/semgrep-rules`) report no findings
- [ ] Scoped `pip-audit` shows no HIGH/CRITICAL vulnerabilities in app `pyproject.toml`

### Compatibility
- [ ] `requires-python` in `pyproject.toml` is correct
- [ ] Node version compatibility verified in CI workflows (not `package.json`)
- [ ] MariaDB syntax compatible with minimum supported version
- [ ] Frappe APIs used are available in target version
- [ ] Redis commands available in minimum supported version

### Infrastructure
- [ ] `pyproject.toml` metadata, `[tool.bench.frappe-dependencies]`, and deps correct
- [ ] `hooks.py` references existing functions (and does not list `frappe` in `required_apps`)
- [ ] CI workflows (`.github/workflows/`) valid and aligned with local linters/tests

### Tests
- [ ] All unit tests pass
- [ ] All integration tests pass
- [ ] Regression tests present for bug fixes
