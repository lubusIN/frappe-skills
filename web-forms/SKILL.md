---
name: web-forms
description: Build public-facing web forms for data collection without Desk access. Use when creating customer submission forms, feedback forms, or self-service portals with Frappe Web Forms.
---

# Frappe Web Forms

Build public-facing web forms for data collection, submissions, and customer self-service.

## When to use

- Creating forms for external users (no Desk access)
- Building support/ticket submission forms
- Collecting customer feedback or registrations
- Enabling self-service data entry portals
- Replacing simple portal pages with form-based workflows

## Inputs required

- Target DocType for form submissions
- Which fields to expose on the web form
- Authentication requirements (login required vs guest)
- Whether users can edit/resubmit entries
- File upload requirements

## Procedure

### 0) Prerequisites

Ensure the target DocType exists and has the fields you want to expose.

### 1) Create the Web Form

1. Type "new web form" in the awesomebar
2. Enter a Title (becomes the URL slug)
3. Select the DocType for record creation
4. Add introduction text (optional, shown above the form)
5. Click "Get Fields" to import all fields, or add fields manually
6. Set field order and which are required
7. Publish the form

### 2) Configure settings

| Setting | Purpose |
|---------|---------|
| Login Required | Require authentication before form access |
| Allow Edit | Let users edit their submitted entries |
| Allow Multiple | Let users submit more than one entry |
| Show as Card | Display in card layout style |
| Max Attachment Size | Limit file upload sizes |
| Success URL | Redirect after successful submission |
| Success Message | Custom message after submission |

### 3) Make it a Standard Web Form (app-bundled)

Check "Is Standard" (visible in Developer Mode) to export the form as files:

```
my_app/
└── my_module/
    └── web_form/
        └── contact_us/
            ├── contact_us.json    # Web form metadata
            ├── contact_us.py      # Server-side customization
            └── contact_us.js      # Client-side customization
```

### 4) Add server-side customization

```python
# contact_us.py
import frappe

def get_context(context):
    """Add custom context variables to the web form."""
    context.categories = frappe.get_all("Support Category",
        filters={"enabled": 1},
        fields=["name", "label"],
        order_by="label asc"
    )
```

**DocType controller (`support_ticket.py`):**

```python
import frappe
from frappe.model.document import Document

# Target DocType controller (for an app-owned, non-submittable standard DocType such as
# `support_ticket.py`; for custom DocTypes, register a `doc_events` `"validate"` handler
# `def validate_support_ticket(doc, method=None):` in `hooks.py` that calls shared logic):
# Frappe v15/v16 Web Form submission does not invoke a module-level validate(doc)
# in the web_form .py file — always enforce server-side checks in the target DocType's lifecycle.
# Before enforcing uniqueness on existing sites, run a migration patch that backfills
# `active_open_email` for existing Open Support Tickets and resolves any duplicate open rows.
class SupportTicket(Document):
    def validate(self):
        if not self.email:
            frappe.throw("Email address is required")

        # Normalize Select status before comparing (Frappe v15/v16 normalizes Select after validate).
        # Declare `active_open_email` as a nullable, unique Data field (`fieldtype: "Data"`, `unique: 1`).
        # (If the DocType is submittable, also sync/validate `active_open_email` in `before_update_after_submit`.)
        normalized_status = frappe.utils.cstr(self.status).strip()
        self.active_open_email = self.email if normalized_status == "Open" else None

# At the public submission boundary, override/guard Frappe's guest-whitelisted
# `frappe.website.doctype.web_form.web_form.accept` via `override_whitelisted_methods` in `hooks.py`
# (a separate custom endpoint alone does not protect `accept`, which the standard Web Form client calls).
# Use a non-colliding `autoname` (e.g. `hash` or `naming_series:`) on `Support Ticket`; if email-based
# naming is used, handle only a verified primary-key conflict for that email without hiding other errors.
# Wrap the insert in `frappe.db.savepoint("web_form_ticket")`. Because `after_commit` callbacks
# registered in `before_insert` OR `after_insert` survive savepoint rollbacks (e.g. if `on_update`
# fails later), register any `after_commit` jobs only after the protected operation succeeds (or use
# an outer transaction boundary that discards callbacks on rollback).
# If ticket existence is private: record `msg_len = len(frappe.local.message_log)` before the
# submission, catch ONLY `frappe.UniqueValidationError` caused by `active_open_email` (let
# unrelated unique errors and `DuplicateEntryError` propagate unless verified as the email-name collision),
# roll back to the savepoint, trim `frappe.local.message_log[msg_len:]` on **both** successful and
# conflicting paths (preserving earlier request messages), and return the exact same privacy-safe response
# (e.g. `{"status": "ok", "message": "Request received."}` without `doc` or `name`). Disable `Allow Edit`
# (or email a tokenized edit link instead of returning a document name in the HTTP response).
```

### 5) Add client-side customization

```javascript
// contact_us.js
frappe.ready(function() {
    // Handle field changes
    frappe.web_form.on("field_change", function(field, value) {
        if (field === "category" && value === "Urgent") {
            frappe.web_form.set_df_property("description", "reqd", 1);
        }
    });

    // Custom validation
    frappe.web_form.validate = function() {
        let data = frappe.web_form.get_values();
        if (data.phone && !data.phone.match(/^\+?[0-9\-\s]+$/)) {
            frappe.msgprint("Please enter a valid phone number");
            return false;
        }
        return true;
    };

    // Custom after-save behavior
    frappe.web_form.after_save = function() {
        frappe.msgprint("Thank you for your submission!");
    };
});
```

### 6) Control permissions

- **Guest access**: Uncheck "Login Required" for fully public forms
- **Portal roles**: Assign portal roles to control which logged-in users see the form
- **User permissions**: Set explicit document-level permissions on the target DocType
- **Row-level access**: Use User Permission rules to restrict which records users can edit

### 7) Style the web form

Web forms use the website theme by default. For custom styling:

```html
<!-- Add custom CSS via Web Form → Custom CSS field -->
<style>
    .web-form-container { max-width: 600px; margin: 0 auto; }
    .web-form-container .form-group { margin-bottom: 1.5rem; }
    .web-form-container .btn-primary { background-color: #2490EF; }
</style>
```

## Verification

- [ ] Web form accessible at the correct URL (`/contact-us`)
- [ ] All fields render correctly
- [ ] Required field validation works
- [ ] Submission creates the correct DocType record
- [ ] Login requirement enforced (if configured)
- [ ] Edit and resubmit work (if configured)
- [ ] File uploads work within size limits
- [ ] Success message/redirect works after submission
- [ ] Custom Python validation runs on submit

## Failure modes / debugging

- **Form not accessible**: Check if published; verify URL slug
- **Permission denied on submit**: Check DocType permissions for Website User or Guest
- **Fields not showing**: Ensure fields are added to the Web Form (not just on the DocType)
- **Custom JS not loading**: Check browser console; ensure file path is correct
- **Validation not firing**: Verify `validate` function in Python file returns/throws correctly
- **Duplicate entries**: Check "Allow Multiple" setting; add custom duplicate detection

## Escalation

- For DocType schema → `doctype-development`
- For Frappe UI portal apps → `frontend-development`
- For API endpoint access → `api-development`

## References

- [references/web-forms.md](references/web-forms.md) — Web Form creation and customization

## Guardrails

- **Validate input server-side**: Never trust client validation; check in `validate()` Python method
- **Use captcha for public forms**: Enable reCAPTCHA for guest-accessible forms to prevent spam
- **Sanitize output**: Escape user-submitted data when displaying; use `frappe.utils.escape_html()`
- **Limit file uploads**: Set max file size and allowed types for attachment fields
- **Check rate limits**: Consider throttling form submissions from same IP

## Common Mistakes

| Mistake | Why It Fails | Fix |
|---------|--------------|-----|
| Missing DocType permissions | "Permission denied" on submit | Grant Create permission to Website User or Guest role |
| Not handling file uploads | Files don't attach to record | Configure Attach field properly; check upload limits |
| XSS vulnerabilities | Security risk | Escape user input in display; use `| e` filter in templates |
| Forgetting to publish form | 404 error | Check "Published" checkbox in Web Form |
| Client-only validation | Invalid data in database | Add `validate()` method in web form Python file |
| Not testing as guest user | Works for admin, fails for users | Test in incognito/logged out mode |
