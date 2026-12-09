# Portal Development

## Overview

- Portals are customer-facing or public interfaces under `www/` (distinct from Desk and full Frappe UI SPAs).
- Use `www/` Jinja pages for lightweight SSR pages, or `web-forms` for simple public submissions.

## Safe `www/` Controller Pattern

Always enforce session/role checks and permissioned reads (`frappe.get_list`) inside `get_context(context)`:

```python
# my_app/www/my_portal.py
import frappe

no_cache = 1

def get_context(context):
    if frappe.session.user == "Guest":
        frappe.throw("Please log in to view this page.", frappe.PermissionError)

    context.title = "My Items"
    context.items = frappe.get_list(
        "ToDo",
        fields=["name", "description", "status"],
        filters={"owner": frappe.session.user},
        limit_page_length=20,
    )
```

- Never use `frappe.get_all()` for user-scoped portal data unless you explicitly verify permissions.
- Never inject raw user input into Jinja with `| safe`.
- Set `no_cache = 1` on authenticated portal pages so one user's rendered HTML is never cached for another.
