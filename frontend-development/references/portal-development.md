# Portal Development

## Overview

- Portals are customer-facing or public interfaces under `www/` (distinct from Desk and full Frappe UI SPAs).
- Use `www/` Jinja pages for lightweight SSR pages, or `web-forms` for simple public submissions.

## Safe `www/` Controller Pattern

Distinguish **protected** vs. **public** portal pages:

- **Protected portal pages:** Reject `Guest` users, enforce any page-level role or permission check (`frappe.only_for(...)` / `frappe.has_permission(...)` — `frappe.get_list()` only filters query results and does not authorize page access), and set `no_cache = 1` so one user's rendered HTML is never cached for another. When adding `Guest` checks and `no_cache = 1` to an existing route (e.g. `/my_portal`), clear its existing server website cache (`frappe.website.utils.delete_page_cache("my_portal")` or `bench --site <site> clear-website-cache`); note that on Frappe v16, browser-cached copies may still persist for up to 300 seconds, so neither `no_cache = 1` nor clearing server cache revokes copies already held by browsers until they expire or an invalidation strategy applies:

```python
# my_app/www/my_portal.py
import frappe

no_cache = 1

def get_context(context):
    if frappe.session.user == "Guest":
        frappe.throw("Please log in to view this page.", frappe.PermissionError)
    # For role-restricted pages, check the required role/permission explicitly:
    # frappe.only_for(["Support Agent", "System Manager"])

    context.title = "My Items"
    context.items = frappe.get_list(
        "ToDo",
        fields=["name", "description", "status"],
        filters={"owner": frappe.session.user},
        limit_page_length=20,
    )
```

- **Public portal pages:** Omit the `Guest` rejection, do **not** filter by `owner = "Guest"`, and set `no_cache = 1` from the outset whenever immediate unpublication is required (do not rely on `delete_page_cache` alone, which cannot clear cached browser copies; when migrating existing pages to `no_cache = 1`, clear server cache via `delete_page_cache("my_public_page")` or `bench --site <site> clear-website-cache`, noting that on Frappe v16 existing browser-cached copies may persist for up to 300 seconds until expiry). Do **not** rely solely on a `published=1` filter in the page controller if `Guest` has DocType `read` permission (direct `/api/resource/Public Article` requests would still expose drafts); instead, either keep `Guest` DocType `read` disabled and query through a public-only helper that enforces `filters={"published": 1}` and returns only safe public fields (`["name", "title", "route"]`), or enforce matching row- and field-level permissions across every access path including REST.
- **Explicit Jinja escaping:** Frappe v15 and v16 create Jinja environments **without autoescape**, so `{{ value }}` renders raw HTML. Always escape untrusted plain text explicitly (`{{ value | e }}`), and sanitize intentionally rich HTML before rendering.
