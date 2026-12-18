---
name: frontend-development
description: Build modern Vue 3 frontend apps using Frappe UI components, Lucide icons, semantic design tokens, senior UI/UX layout patterns, data composables, state QA, and safe portal pages. Use when creating, designing, or updating custom frontends, SPAs, or portal interfaces for Frappe applications.
---

# Frappe Frontend Development

Build custom Frappe frontends with **Frappe UI** (Vue 3 + Tailwind CSS + Lucide icons) and safe portal pages.

## When to use

- Building or updating a custom Vue 3 SPA for a Frappe app
- Using Frappe UI components (`Button`, `Dialog`, `ListView`, `FormControl`, etc.)
- Linking frontend views to Frappe APIs (`useCall`, `useList`, `useDoc`, `useNewDoc`, `useDoctype`)
- Styling with Frappe UI semantic tokens (`bg-surface-*`, `text-ink-*`, `border-outline-*`)
- Creating lightweight SSR portal pages under `www/`

*(For standard Desk Form/List/Dialog/Workspace customizations inside `/app`, use the `desk-customization` skill instead.)*

## Inputs required

- App name and whether a `frontend/` directory already exists
- Approach: **Frappe UI SPA** (Vue 3 + Vite) vs. **Portal page** (`www/` Jinja) vs. **Desk extension** (`desk-customization`)
- Auth model (authenticated app users vs. guest/public routes)
- DocTypes and `@frappe.whitelist()` endpoints involved

## Core Contracts (Non-Negotiable)

1. **Frappe UI first (Vue frontends):** For Vue 3 SPAs, always use `frappe-ui` components for interactive controls, forms, dialogs, badges, and lists, while allowing `router-link` for SPA navigation and semantic HTML elements where appropriate (reserving `<div>`/`<section>` for layout). In lightweight `www/` Jinja portals without a Vue mount, accessible native HTML controls (`<button>`, `<form>`, `<input>`) are expected.
2. **Semantic tokens only:** Style surfaces, text, and borders with `bg-surface-*`, `text-ink-*`, and `border-outline-*` so dark mode (`[data-theme="dark"]`) works automatically. Never use raw `bg-gray-*`, `text-gray-*`, hardcoded hex values, or manual `dark:` surface overrides.
3. **Lucide icons only:** On `frappe-ui` `v1+`, use `lucide-<name>` classes (`<span class="lucide-plus size-4" aria-hidden="true" />`) or component icon props (`icon-left="lucide-plus"`). On `frappe-ui` `0.1.x` (`>= 0.1.261`), pass `<LucidePlus />` through a slot and add `lucideIcons: true` alongside `frappeProxy`, `jinjaBootData`, and `buildConfig.indexHtmlPath` in `frappeui({ ... })` (on `< 0.1.261` without `lucideIcons`, import Lucide Vue icons directly). Never use emojis as icons.
4. **All 4 API states:** Every data-driven view must handle **loading**, **error** (`<ErrorMessage />`), **empty**, and **success** states explicitly.
5. **No CSRF / URL hacks:** Use relative `/api/...` paths with Vite proxy + CSRF token handling — never hardcode host URLs or recommend `ignore_csrf`.

## Procedure

### 1) Scaffold or inspect the frontend

```bash
cd apps/<my_app>
npx degit frappe/frappe-ui-starter frontend
cd frontend && yarn && yarn dev
```

Verify `vite.config.js` (with `frappe-ui/vite` and `/api` + `/socket.io` proxy) and `tailwind.config.js` (with `frappe-ui/tailwind` preset) — see [references/tokens-and-theming.md](references/tokens-and-theming.md) and [references/data-composables.md](references/data-composables.md).

### 2) Connect to Frappe APIs & DocTypes

Use Frappe UI composables (`useCall`, `useList`, `useDoc`) or match existing `createResource`/`createListResource` patterns if updating an older app. Use `useNewDoc` when the installed `frappe-ui` package exports it (for example, `0.1.261`). Otherwise, use `createListResource().insert` (for example, on `0.1.132`). Enforce auth bootstrap (redirect `Guest` → `/login` on protected routes while keeping public SPA routes accessible) and handle `loading` / `error` / `empty` states.

→ Full API, proxy, CSRF & realtime guide: [references/data-composables.md](references/data-composables.md)

### 3) Design & build UI with Frappe UI components, tokens & shells

Follow exact prop, slot, and `v-model` contracts for `Button`, `FormControl`, `Dialog`, `ListView`, `Badge`, `Dropdown`, and `FileUploader`, alongside senior UI/UX layout restraint and CRM/Helpdesk app-shell patterns.

→ Component & Lucide icon specs: [references/components.md](references/components.md)  
→ Semantic tokens & dark mode: [references/tokens-and-theming.md](references/tokens-and-theming.md)  
→ UI design rules & layout judgment: [references/ui-design-rules.md](references/ui-design-rules.md)  
→ App shells & split views: [references/app-shells.md](references/app-shells.md)  
→ Mobile & responsive layouts: [references/mobile-patterns.md](references/mobile-patterns.md)  
→ State mapping & Playwright QA: [references/ui-states-verification.md](references/ui-states-verification.md)

### 4) Build & serve (or create `www/` portal pages)

- SPA: configure the starter's production HTML output destination (`buildConfig.indexHtmlPath: '../my_app/www/my_app.html'` on `0.1.x`, or `frontendRoute` on `v1+` in `vite.config.js`), Vue Router `base` (`/my_app/`), and matching `website_route_rules` in `hooks.py` (`{"from_route": "/my_app/<path:app_path>", "to_route": "my_app"}`) so direct requests and refreshes on nested routes resolve to `my_app.html` (do not leave output under `my_app/apps` or use `/frontend` unless `/frontend` is your route), then run `cd frontend && yarn build`.
- Portal (`www/`): require `Guest` rejection on protected pages, explicit public-record filters and minimal public fields on public pages (even when using `frappe.get_list()`), and `no_cache = 1` whenever page output varies by user — see [references/portal-development.md](references/portal-development.md).

## Verification

- [ ] `yarn dev` and `yarn build` succeed without errors
- [ ] All interactive elements use `frappe-ui` components and `lucide-*` icons
- [ ] All colors use `bg-surface-*`, `text-ink-*`, `border-outline-*` (tested in both light and dark themes)
- [ ] Loading, error, empty, and success states are all handled
- [ ] Auth redirect (`Guest` → `/login` on protected routes, public routes accessible) and CSRF work via proxy without hardcoded URLs

## Escalation

- Desk Form/List/Workspace scripts → `desk-customization`
- Backend `@frappe.whitelist()` APIs → `api-development`
- Security/hygiene review → `code-review`

## References

- [references/components.md](references/components.md) — Core `frappe-ui` component props, slots & Lucide icons
- [references/data-composables.md](references/data-composables.md) — `useList`, `useDoc`, `useCall`, Vite proxy, CSRF & realtime
- [references/tokens-and-theming.md](references/tokens-and-theming.md) — Semantic tokens, dark mode & Tailwind preset
- [references/ui-design-rules.md](references/ui-design-rules.md) — Senior UI/UX design rules, typography & lane alignment
- [references/app-shells.md](references/app-shells.md) — CRM/Helpdesk/HRMS app shells & split views
- [references/mobile-patterns.md](references/mobile-patterns.md) — Responsive drawers, split views, card lists & filter sheets
- [references/ui-states-verification.md](references/ui-states-verification.md) — State-machine mapping & Playwright visual verification
- [references/portal-development.md](references/portal-development.md) — Safe `www/` Jinja portal pages
