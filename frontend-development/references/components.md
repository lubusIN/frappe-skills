# Frappe UI Components & Lucide Icons

Always use `frappe-ui` components for interactive controls and data display.
Reserve raw HTML elements (`<div>`, `<section>`, `<header>`) strictly for layout
structure (Flexbox, Grid, spacing).

---

## 1. Lucide Icon Standard

Frappe UI uses **Lucide** icons. Never use emojis, hand-rolled SVGs for standard
UI icons, or legacy icon fonts.

- **Inline CSS class (`v1+` Tailwind preset or class generator; on `0.1.261` use `<LucideEdit class="size-4 text-ink-gray-6" aria-hidden="true" />`):**
  ```html
  <span class="lucide-edit size-4 text-ink-gray-6" aria-hidden="true" />
  ```
- **Component icon props** (`icon`, `icon-left`, `icon-right`):
  - **Frappe UI `v1+`:** pass `lucide-*` strings directly:
    ```vue
    <Button variant="solid" icon-left="lucide-plus">New Record</Button>
    <Button variant="ghost" icon="lucide-more-horizontal" aria-label="More actions" />
    ```
  - **Frappe UI `0.1.x` (e.g. `0.1.261`):** `Button` passes icon string props to `FeatherIcon` and renders fallback circles for `lucide-*` strings. Render Lucide components via slots instead (or upgrade `frappe-ui` to `v1+`):
    ```vue
    <Button variant="solid">
      <template #prefix><LucidePlus class="size-4" aria-hidden="true" /></template>
      New Record
    </Button>
    ```
- **Vite auto-import (when `frappe-ui/vite` has `lucideIcons: true`):**
  ```vue
  <LucideArrowRight class="size-4 text-ink-gray-5" />
  ```

---

## 2. Core Component Contracts

### Buttons & Actions

| Component | Key Props | Notes |
|-----------|-----------|-------|
| `Button` | `variant` (`solid`, `subtle`, `outline`, `ghost`), `theme` (`gray`, `blue`, `green`, `red`), `size` (`sm`, `md`, `lg`, `xl`), `loading`, `disabled`, `icon`, `icon-left`, `icon-right` | Use `variant="solid"` for the single primary action per view; `subtle`/`outline`/`ghost` for secondary actions. |
| `Dropdown` | `options` (`[{ label, icon, onClick, condition? }]`), `placement` | Use for row actions or overflow menus instead of crowding toolbars. |

### Inputs & Forms

| Component | Binding | Key Props / Notes |
|-----------|---------|-------------------|
| `FormControl` | `v-model` | **v1:** `text`, `email`, `password`, `number`, `textarea`, `select`, `combobox` (single), `multiselect` (multiple), `checkbox`. (**v0.x legacy:** `autocomplete`). Supports `label`, `description`, `required`, `size`. |
| `TextInput` | `v-model` | `type`, `placeholder`, `variant` (`subtle`, `outline`), `debounce`. |
| `Textarea` | `v-model` | `rows`, `placeholder`, `variant`. |
| `Select` | `v-model` | `options` (`string[]` or `[{ label, value }]`), `placeholder`. |
| `Combobox` / `Autocomplete` | `v-model` | Searchable single/multi selection for Link-like fields. |
| `Switch` / `Checkbox` | `v-model` | `label`, `description`, `disabled`. |
| `DatePicker` / `DateTimePicker` | `v-model` | Returns ISO date/datetime strings compatible with Frappe backend. |
| `FileUploader` | `@success` | Uploads directly to `/api/method/upload_file` with progress and file-type validation (`fileTypes`). |

### Display & Feedback

| Component | Key Props / Slots | Notes |
|-----------|-------------------|-------|
| `Badge` | `variant` (`solid`, `subtle`, `outline`, `ghost`), `theme` (`gray`, `blue`, `green`, `orange`, `red`), `size` | Use for status pills; never invent custom colored pill `<div>`s. |
| `Avatar` | `label`, `image`, `size` (`xs`, `sm`, `md`, `lg`, `xl`, `2xl`) | Auto-generates initials fallback when `image` is missing. |
| `Alert` | `title`, `description`, `theme` (`info`, `warning`, `error`, `success`) | Inline contextual banners. |
| `ErrorMessage` | `message` | **Never pass unsanitized server errors** (`v0.1.132` renders `v-html`); render plain text or sanitize HTML first. |
| `LoadingIndicator` / `LoadingText` | `text` | Always show during `loading` states; avoid blank flashes. |
| `Tooltip` | `text`, `placement` | Required on icon-only buttons alongside `aria-label`. |
| `Breadcrumbs` | `items` (`[{ label, route }]`) | Standard top-bar navigation trail. |

### Overlays, Navigation & Data Views

| Component | Binding / Slots | Notes |
|-----------|-----------------|-------|
| `Dialog` | **v1:** `v-model:open`, direct props (`title`, `size`, etc.), default content slot<br>**v0.x (legacy):** `v-model`, `:options="{ title, size, actions }"` | **v1** uses direct props and default slot; **v0.x** uses `#body-content` and `#actions` slots. |
| `Popover` | **v1:** `v-model:open`, `#trigger`, default content slot<br>**v0.x (legacy):** `v-model:show`, `#target`, `#body` | Lightweight floating menus/filters; verify installed `frappe-ui` major version. |
| `Tabs` | `v-model` (active index), `tabs` (`[{ label, icon, content? }]`) | Use `#tab-panel` or default slot. |
| `ListView` | `columns`, `rows`, `rowKey`, `options` (`selectable`, `showTooltip`, `resizeColumn`) | **v1:** experimental — import from `frappe-ui/experimental` (not root `frappe-ui`). Slots: `#cell="{ column, row, item }"`. |
| `Sidebar` | `header`, `sections`, `footer` | Standard collapsible app navigation shell. |
| `TextEditor` | `v-model`, `content`, `editable`, `placeholder` | TipTap-based rich text editor. |

---

## 3. Rules to Prevent Common Component Bugs

- **Verify `v-model` prop names** in the project's installed `frappe-ui` version when using `Dialog` or `Popover` (`v-model` vs `v-model:open` / `v-model:show`).
- **Never wrap interactive `<div>`s with `@click`:** Use `<Button>` or `<router-link>` so keyboard navigation and focus states work automatically.
- **Keep `ListView` cells declarative:** Render `Badge`, `Avatar`, and `lucide-*` icons inside `#cell` slots instead of mutating row objects.
- **Avoid nested dialogs:** Never open a `<Dialog>` from inside another `<Dialog>` — use a side panel or sub-view instead. For confirmation modals, use `Dialog`'s flat `:actions` prop on **v1** (`options.actions` on **v0.x**).
- **Truncated text tooltips:** Pair `truncate` labels with `<Tooltip :text="fullText" :disabled="!isTruncated">` so long values stay readable.
