# Frappe Framework Guards

Before flagging a missing permission check or reporting a security issue, verify
whether the Frappe framework already enforces a guard one layer down — or
silently skips it. Checking this prevents both false positives and missed leaks.

---

## 1. Document-Layer Writes vs. Direct DB Bypasses

`Document` lifecycle methods invoke `check_permission()` automatically:

| Call | Permission checked | Notes |
|------|--------------------|-------|
| `doc.insert()` | `create` | Guarded unless `ignore_permissions=True` |
| `doc.save()` | `write` | Guarded unless `ignore_permissions=True` |
| `doc.submit()` / `update_after_submit` | `submit` | Guarded unless `ignore_permissions=True` |
| `doc.cancel()` | `cancel` | Guarded unless `ignore_permissions=True` |
| `doc.delete()` / `frappe.delete_doc()` | `delete` | Guarded unless `ignore_permissions=True` |
| `frappe.get_doc(dt, name, check_permission=True)` | `read` | Enforced on v16+; on v15 require explicit `doc.check_permission("read")` |
| `get_mapped_doc(...)` | `read` (source) + `create` (target) | Guarded unless `ignore_permissions=True` |

**What bypasses the document layer (real risk if unguarded):**

- `frappe.get_doc(dt, name)` **without** `check_permission=True` (loads without checking permissions)
- `frappe.db.set_value()`, `frappe.db.set_single_value()`, `doc.db_set()`, `doc.db_update()`
- `frappe.db.delete()`, `frappe.db.truncate()`, raw DML via `frappe.db.sql()`
- Any document method called with `ignore_permissions=True` or `doc.flags.ignore_permissions = True`

**Source-vs-target trap:** If an endpoint reads Document A (via `get_doc` or `db.get_value`) to build and `insert()` Document B, the framework only checks `create` on B — not `read` on A. Verify both separately.

---

## 2. Reads: Permissioned vs. Unpermissioned

| Call | Applies user permissions? | Notes |
|------|---------------------------|-------|
| `frappe.get_list(...)` | **Yes** | Enforces DocType & User Permissions |
| `frappe.get_all(...)` / `frappe.db.get_all(...)` | **No** | Bypasses permissions by default |
| `frappe.db.get_value()`, `get_values()`, `exists()`, `count()`, `sql()` | **No** | Raw DB layer — checks nothing |
| `frappe.qb.get_query(...)` | **No** (by default) | On v16+, `ignore_permissions=True` is default (pass `False` to enforce); on v15, `get_query` does not accept `ignore_permissions` — use `frappe.get_list()` |
| `frappe.qb.DocType(...).run()` | **No** | Raw Query Builder — checks nothing |

Switching from `frappe.db.sql` to `frappe.qb` fixes SQL injection, **not** authorization. Always verify whether user permissions are still enforced.

---

## 3. HTTP Reachability Rules

- **Standalone `@frappe.whitelist()` functions:** Always reachable over HTTP at `/api/method/<dotted.path>`, even if zero callers exist in the repository.
- **DocType controller `@frappe.whitelist()` methods:** Reachable via `/api/method/run_doc_method` (which only checks **`read`** permission on the document) or `/api/v2/document/<doctype>/<name>/method/<method>` (`read` for GET, `write` for POST).
  - *Critical trap:* If a controller `@frappe.whitelist()` method writes using `db_set()` or `frappe.db.set_value()`, any role with `read` (even without `write`) can mutate data through `run_doc_method`.
- **Background jobs (`frappe.enqueue("app.mod.fn")`):** Not HTTP-reachable unless `fn` also has `@frappe.whitelist()`.
- **DocType permlevel 0 & `/api/resource/<DocType>` check:** Every DocType with `create`/`write`/`read`/`cancel`/`delete` in its JSON `permissions` (or `Custom DocPerm`) is directly reachable via `/api/resource/<DocType>` and Desk. Authorisation checks placed only in `api/` or `services/` do **not** protect `/api/resource/<DocType>` — enforce them across every applicable controller lifecycle hook (`before_insert`, `validate`, `before_update_after_submit`, `before_cancel`, `on_trash`, `has_permission`; `validate` alone does not protect submitted-doc updates, cancellation, or deletion) or restrict DocPerms. On Frappe v15/v16, `DocShare` may also grant read access despite a denying `has_permission` hook; block the share before it is created when shared-document access must be prohibited. Because a `frappe.get_list()` filter does **not** protect direct `/api/resource/<DocType>/<name>` reads, revoke any existing shares or enforce the restriction on every direct read path (including controller `onload` / REST / custom APIs) even when `has_permission` denies access. Keep these Frappe DocType permission rules in mind:
  - **Only permlevel 0** gates document access (permlevel > 0 is field-level only).
  - **Automatic roles** (`Guest`, `All`, `Desk User`, `Administrator`) are assigned by user type; if a DocType grants `read` at permlevel 0 to `All` or `Desk User`, every matching user can read it by design.
  - **Child tables (`istable: 1`)** have empty `permissions` arrays and inherit authorization from their parent DocType.
  - **Link/search queries** check `select`, not `read` — and `@validate_and_sanitize_search_inputs` only sanitizes `searchfield`, `start`, and `page_len` (it does **not** sanitize `filters` or check permissions).
  - Before reporting a controller method as exposed, check both the DocType JSON's `permissions` array and effective permissions / Document Shares (`DocShare`) — `run_doc_method` checks the resulting document permission, so an admin-only JSON table alone does not exclude shared non-admin access.

---

## 4. Parameter Type Validation Caveat

From Frappe 15+, `@frappe.whitelist()` validates scalar type annotations via
Pydantic and rejects mismatched complex types (like dicts or lists) with HTTP
417 — **with three important traps**:

1. `from __future__ import annotations` turns annotations into strings and skips runtime enforcement.
2. `filters: dict` validates only the outer container; inner values can still contain ORM operator lists (`{"key": ["!=", ""]}`).
3. Default values widen accepted types (`name: str = {}` accepts a dict; `bool` also accepts `int`/`float`).

Always validate untrusted inputs explicitly with `isinstance()` at trust boundaries.

---

## 5. Refutation Check (Before Reporting)

Before reporting any security candidate, confirm all three:

1. **Reachable:** There is a real HTTP/portal/hook path from an untrusted actor to the sink.
2. **Unguarded:** Neither the endpoint, a caller, nor the framework layer above/below enforces the required permission or validation.
3. **Impactful:** The actual effect exceeds the actor's authorized scope (e.g., reading unrelated tables via SQL injection or crossing tenant/user boundaries, even if the actor has `read` on the queried DocType).
