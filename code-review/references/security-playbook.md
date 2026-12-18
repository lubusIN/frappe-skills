# Security Playbook

A structured deep-dive guide for uncovering security defects in Frappe
applications — especially exposed REST APIs, broken access controls, injection
vectors, and data leaks.

Use this playbook alongside [framework-guards.md](framework-guards.md) so every
reported issue is reachable, unguarded, and backed by a concrete fix.

---

## Step 1: Map the Attack Surface First

When auditing a full app or a feature touching APIs/routes, build an inventory
before reading files in isolation:

1. **Whitelisted endpoints:** Search for `@frappe.whitelist` across `api/`, `doctype/`, and utility modules. Note which ones set `allow_guest=True`.
2. **Portal & web routes:** Inspect `www/` (`.py` controllers + `.html` templates) and `website_route_rules` in `hooks.py`.
3. **Hooks & overrides:** Check `hooks.py` for `override_whitelisted_methods`, `permission_query_conditions`, `has_permission`, `doc_events`, and `scheduler_events`.
4. **Permissions baseline:** Review each relevant DocType JSON's `permissions` table to know which roles already have `read`, `write`, `create`, or `delete`.

---

## Step 2: Security Scopes

### A. Exposed REST APIs & Broken Access Control

- **Missing authentication / role checks:** `@frappe.whitelist()` methods performing admin, financial, or cross-user actions without `frappe.only_for(...)` or `frappe.has_permission(...)`. Remember that any logged-in user (including Website Users) can call a plain `@frappe.whitelist()` endpoint.
- **IDOR (Insecure Direct Object Reference):** Endpoints accepting `docname`, `name`, `user`, `email`, or `owner` and reading/updating records via `frappe.get_doc`, `db.get_value`, or `db.set_value` without checking `frappe.has_permission(doctype, ptype, docname)` (do not treat `doc.owner == frappe.session.user` alone as sufficient unless an explicit policy grants ownership-based access).
- **`frappe.get_all()` / `frappe.db.*` data leaks:** Whitelisted methods returning `frappe.get_all()`, `db.get_all()`, `db.get_value()`, or raw `frappe.qb` results without permission filtering. Prefer `frappe.get_list()` (or `frappe.qb.get_query(..., ignore_permissions=False)` on Frappe v16+), and note that `frappe.get_list()` alone does **not** invoke `has_permission` hooks and `permission_query_conditions` alone is insufficient for shared-record rules — add an explicit filter or custom-rule check whenever per-document or shared-record rules apply.
- **`run_doc_method` write escalation:** Controller `@frappe.whitelist()` methods that mutate state via `db_set()`, `db.set_value()`, or `db.delete()` — `run_doc_method` only checks `read`, allowing read-only users to write.
- **Careless `ignore_permissions=True`:** Flag `ignore_permissions=True` / `flags.ignore_permissions = True` whenever reachable from user input without explicit prior authorization in Python.
- **Source-vs-target permission gap:** Copying fields from Document A to create Document B without checking `read` permission on A.

### B. Guest Endpoints, Webhooks & `www/` Routes

- **`allow_guest=True` endpoints:** Never use guest access as a shortcut around login. Verify strict input allowlists, zero PII/internal ID exposure, and rate limiting (`@frappe.rate_limiter.rate_limit(...)`).
- **Unverified webhooks:** Guest webhook handlers must verify cryptographic signatures (HMAC using a constant-time comparison like `hmac.compare_digest`) before trusting payloads.
- **Signed / one-time URLs:** Validate signatures against the URL query parameters alone — not merged `frappe.form_dict` (which combines query string and POST body and can enable replay or parameter smuggling) — and ensure the action reads only those verified query values (or rejects conflicting POST body parameters). Expire tokens by both time and single use.
- **Portal (`www/`) controllers:** Verify `if frappe.session.user == "Guest": frappe.throw(..., frappe.PermissionError)` and role checks before querying or rendering private records in `get_context()`.

### C. Injection & Dynamic Execution

- **SQL injection:** Flag string concatenation, `%` formatting, or f-strings inside `frappe.db.sql()` / `frappe.db.multisql()`. Require `frappe.qb` or parameterized `%s` tuple arguments.
- **ORM filter operator injection:** Untrusted dict/list values passed directly into `filters=` (e.g., `{"api_key": ["!=", ""]}`). Enforce `isinstance(val, str)` (or expected scalar types) at entry.
- **Dynamic dispatch & code execution:** Never use `eval()`, `exec()`, `pickle.loads()`, or `yaml.load()` (unsafe). Never pass client-controlled strings to `frappe.get_attr()`, `importlib.import_module()`, or `frappe.call()` without a strict allowlist.
- **XSS:** Never inject unescaped user input via `innerHTML`, `v-html`, `frappe.utils.html` bypasses, or Jinja `| safe`. Escape at render time.

### D. Filesystem, SSRF & Secrets

- **Path traversal:** Never join user-controlled filenames with `os.path.join()` or `open()` without canonicalizing (`os.path.realpath`) and verifying the path stays inside the intended site/private directory. Prefer the `File` DocType API.
- **SSRF (Server-Side Request Forgery):** Flag `requests.*`, `httpx`, `urllib`, or `make_get_request` / `make_post_request` taking user-supplied URLs without scheme (`https` only), resolving and validating **every** IP address against private/loopback/link-local/metadata ranges, binding the HTTP connection to the validated IP (preventing DNS rebinding / hostname re-resolution), and disabling redirects (`allow_redirects=False`) or applying the same IP validation and connection binding to every redirect destination.
- **Secrets & credentials:** Store tokens, invitation keys, and API secrets hashed or in `Password` fields (`doc.get_password(...)`), never in plain `Data` fields (which are readable via REST/Desk), committed configs, logs, or API responses.

### E. Frappe Architecture & Privilege Escalation Traps

- **`/api/resource/<DocType>` bypassing `services/`:** Never rely solely on `api/` or `services/` functions for authorization if the DocType grants `create`/`write`/`read`/`cancel`/`delete` DocPerms to non-admin roles. Attackers can hit `/api/resource/<DocType>` directly to create shares, tokens, or invitations, cancel/delete records, or flip flags like `is_revoked=0`. Enforce authorization across every applicable controller lifecycle hook (`before_insert`, `validate`, `before_update_after_submit` for submitted docs, `before_cancel`, `on_trash`, `has_permission`) — `validate` alone does not protect submitted-document updates, cancellation, or deletion — or restrict DocPerms. Also note that on Frappe v15/v16, `DocShare` can grant read access despite a denying `has_permission` hook; block the share before creation when shared-document access must be prohibited. For existing shares, add an explicit filter to `frappe.get_list()` queries **and** revoke existing shares or enforce the restriction across **every** document-read entry point (including `/api/resource/<DocType>/<name>`, `frappe.desk.form.load.getdoc`, `frappe.client.get`, and custom APIs — a `get_list` filter alone does not protect direct document reads).
- **File attachment hijacking (`File` DocType):** Never re-point `attached_to_doctype` / `attached_to_name` on an existing `File` (or accept client-supplied `/private/files/...` paths) without verifying the caller owns or has `read` permission on that `File` and that it is unattached. Never trust client-controlled `is_private=0` for sensitive uploads, and do not gate permission checks on a single `if doctype == "..."` branch while leaving other DocTypes unguarded.
- **`login_as()` & 2FA / session escalation:** Flag any `frappe.local.login_manager.login_as(...)`, `frappe.set_user(...)`, or custom auth/magic-link/SSO endpoint reachable from guest or invitation flows that bypasses password checks or Frappe's Two-Factor Authentication (`two_factor.should_run_2fa`).
- **OTP, passphrase & token strength:** Verify that OTP/2FA/passphrase checks are rate-limited (`@frappe.rate_limiter.rate_limit`), expire quickly, use `secrets` (never `random`), and compare tokens/HMACs with `hmac.compare_digest` (not `==`).
- **CSRF & GET state mutations:** Frappe skips CSRF validation on `GET` requests, and Frappe v15 resource `GET` routes can still invoke whitelisted controller methods despite `methods=["POST"]`. Flag any state-changing `@frappe.whitelist()` endpoint without `@frappe.whitelist(methods=["POST"])` (and on v15, require an explicit `if frappe.request and frappe.request.method != "POST": frappe.throw(..., frappe.PermissionError)` check inside controller methods or upgrade to a version enforcing it), as well as any code setting `ignore_csrf`.
- **Role & Desk escalation:** Audit endpoints that assign roles (`add_roles`, `Has Role`, `role_profile_name`) with `ignore_permissions=True` — verify callers cannot grant `System Manager` or `desk_access=1` roles to themselves or Website Users.
- **Installers & `Custom DocPerm` side effects:** Audit `setup/install.py` and patches for `Custom DocPerm` creation. Adding the first `Custom DocPerm` on a core DocType replaces its standard permissions (locking out existing roles), and granting `write` on `Email Template` (Jinja SSTI via `frappe.db.sql`/`get_all` in safe globals), `Email Account` (SMTP/credential capture), or `Property Setter` leads to full-site compromise.
- **Hierarchy moves & revocation lifecycle:** On tree/folder models, verify write/move permission on **both** source and target parent before re-parenting (`update`, `bulk_move`). Ensure unsharing/revocation invalidates active tokens/links, and never authorize based on historical ownership ("ever created a share") or allow a revoked user to reactivate their own row.
- **Destructive maintenance / demo endpoints:** Endpoints like `clear_demo_data` or `cleanup_old_logs` must enforce admin/role checks and scope deletions strictly (e.g. by explicit flag or owner) so they cannot delete other users' records.

---

## Step 3: Verification Bar (Every Finding Must Answer)

Do not report vague "potential" issues. Every security finding must include:

1. **Actor & Entry Point:** Who can call this, and via which route/hook (`file:line`)?
2. **Untrusted Input → Sink:** How the input reaches the unguarded read/write/execution sink.
3. **Impact:** What data is exposed or modified, or what privilege boundary is crossed.
4. **Concrete Fix:** Exact replacement code (e.g., `frappe.has_permission(...)`, `frappe.get_list(...)`, `isinstance(...)`, or `frappe.qb`).
