# Frappe UI Semantic Tokens & Theming

Frappe UI uses semantic Tailwind CSS tokens that map to CSS custom properties
and **automatically adapt to `[data-theme="dark"]`**.

---

## 1. Core Token Groups

| Purpose | Token Prefix | Common Examples | Avoid |
|---------|--------------|-----------------|-------|
| **Backgrounds / Surfaces** | `bg-surface-*` | `bg-surface-white`, `bg-surface-gray-1`, `bg-surface-gray-2`, `bg-surface-cards`, `bg-surface-modal` | `bg-white`, `bg-gray-50`, `bg-gray-100`, `bg-[#...]` |
| **Text / Icons** | `text-ink-*` | `text-ink-gray-9` (primary), `text-ink-gray-7` (body), `text-ink-gray-5` (muted), `text-ink-red-3`, `text-ink-green-3` | `text-gray-900`, `text-black`, `text-[#...]` |
| **Borders / Dividers** | `border-outline-*` | `border-outline-gray-1`, `border-outline-gray-2`, `border-outline-gray-3` | `border-gray-200`, `border-[#...]` |

---

## 2. Dark Mode Rules

- **No manual `dark:` overrides for standard surfaces/text/borders:** Because
  `bg-surface-*`, `text-ink-*`, and `border-outline-*` flip automatically under
  `[data-theme="dark"]`, adding `dark:bg-gray-900` creates mismatched themes.
- **No raw hex values:** Never write `bg-[#f8f9fa]` or `text-[#333]` in Vue
  templates or CSS.
- **Check contrast in both themes:** Keep body text at `text-ink-gray-7` or
  higher; reserve `text-ink-gray-5` for secondary captions and metadata.

---

## 3. Tailwind Preset Configuration

Ensure `tailwind.config.js` loads the Frappe UI preset and scans `frappe-ui`
components so semantic tokens and component styles compile cleanly:

```javascript
import frappeUIPreset from 'frappe-ui/tailwind'

export default {
  presets: [frappeUIPreset],
  content: [
    './index.html',
    './src/**/*.{vue,js,ts,jsx,tsx}',
    './node_modules/frappe-ui/src/components/**/*.{vue,js,ts,jsx,tsx}',
  ],
}
```

*(For older `frappe-ui` versions using CommonJS, `require('frappe-ui/src/utils/tailwind.config')` provides the same preset.)*

---

## 4. Layout & Typography Tokens

- **Spacing:** Use Flexbox/Grid + `gap-*` and `p-*` (`gap-2`, `gap-3`, `gap-4`, `p-4`, `p-6`) rather than ad-hoc margins between siblings.
- **Typography scale:** Use standard Tailwind/Frappe UI sizes (`text-xs` 12px only for dense metadata/labels, `text-sm` 13–14px for UI body/controls, `text-base` 16px+ for headings) with `font-medium` / `font-semibold` for hierarchy.
- **Radius:** Stick to consistent radii (`rounded`, `rounded-md`, `rounded-lg`) matching `frappe-ui` controls.
