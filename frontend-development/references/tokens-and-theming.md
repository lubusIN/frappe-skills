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
// frappe-ui 0.1.x (synchronous ESM config; derives package root from exported `frappe-ui/tailwind` entry)
import path from 'node:path'
import { createRequire } from 'node:module'
import frappeUIPreset from 'frappe-ui/tailwind'

const require = createRequire(import.meta.url)
const presetPath = require.resolve('frappe-ui/tailwind')
const frappeUIPath = path.resolve(path.dirname(presetPath), '..')

export default {
  presets: [frappeUIPreset],
  content: [
    './index.html',
    './src/**/*.{vue,js,ts,jsx,tsx}',
    `${frappeUIPath}/src/**/*.{vue,js,ts,jsx,tsx}`,
  ],
}
```

```javascript
// Legacy frappe-ui fallback (e.g. 0.1.200 when `frappe-ui/tailwind` export is absent;
// loaded via Tailwind's jiti config loader — versions 0.1.200/0.1.261 have JSON import limits in native Node ESM)
import path from 'node:path'
import { createRequire } from 'node:module'
import legacyPresetModule from 'frappe-ui/src/utils/tailwind.config.js'

const require = createRequire(import.meta.url)
const presetPath = require.resolve('frappe-ui/src/utils/tailwind.config.js')
const frappeUIPath = path.resolve(path.dirname(presetPath), '../..')
const legacyPreset = legacyPresetModule.default ?? legacyPresetModule

export default {
  presets: [legacyPreset],
  content: [
    './index.html',
    './src/**/*.{vue,js,ts,jsx,tsx}',
    `${frappeUIPath}/src/**/*.{vue,js,ts,jsx,tsx}`,
  ],
}
```

```javascript
// frappe-ui v1+ (spreads exported content paths including experimental/SpriteIcons)
import frappeUIPreset, { content as frappeUIContent } from 'frappe-ui/tailwind'

export default {
  presets: [frappeUIPreset],
  content: [
    './index.html',
    './src/**/*.{vue,js,ts,jsx,tsx}',
    ...frappeUIContent,
  ],
}
```

---

## 4. Layout & Typography Tokens

- **Spacing:** Use Flexbox/Grid + `gap-*` and `p-*` (`gap-2`, `gap-3`, `gap-4`, `p-4`, `p-6`) rather than ad-hoc margins between siblings.
- **Typography scale:** Use the active `frappe-ui` preset scale (`text-xs` 12px for dense metadata/labels, `text-sm` 13–14px for UI body/controls; note that in the `0.1.261` preset `text-base` is `14px`, so use `text-lg` / `text-xl` for `16px+` headings on `0.1.261`) with `font-medium` / `font-semibold` for hierarchy.
- **Radius:** Stick to consistent radii (`rounded`, `rounded-md`, `rounded-lg`) matching `frappe-ui` controls.
