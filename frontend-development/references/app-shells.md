# Frappe App Shells & Layout Patterns

Standard layout patterns derived from official Frappe apps (CRM, Helpdesk,
HRMS), updated to use **Frappe UI semantic tokens** (`bg-surface-*`,
`text-ink-*`, `border-outline-*`) and **Lucide icons** (`lucide-*`).

---

## 1. Standard App Shell (Sidebar + Header + Content)

```
┌─────────────────────────────────────────────────────────────┐
│ Sidebar          │ Header (Breadcrumbs, Search, Primary CTA)│
│                  ├──────────────────────┬───────────────────┤
│ - App header     │ List / Main View     │ Detail Panel      │
│ - Nav links      │                      │ (optional split)  │
│ - Views/Filters  │                      │                   │
│ - User/Theme     │                      │                   │
└──────────────────┴──────────────────────┴───────────────────┘
```

```vue
<template>
  <div class="flex h-screen bg-surface-white text-ink-gray-9">
    <!-- Desktop sidebar (below `lg`, use a mobile navigation drawer — see mobile-patterns.md) -->
    <aside class="hidden lg:flex w-56 shrink-0 border-r border-outline-gray-1 bg-surface-gray-1 flex-col">
      <div class="px-3 py-3 border-b border-outline-gray-1 flex items-center justify-between">
        <span class="text-sm font-semibold text-ink-gray-9">My App</span>
      </div>

      <nav class="flex-1 p-2 space-y-0.5 overflow-y-auto">
        <Button
          v-for="item in navItems"
          :key="item.name"
          variant="ghost"
          class="w-full justify-start"
          :icon-left="item.icon"
          @click="navigate(item.route)"
        >
          {{ item.label }}
        </Button>
      </nav>
    </aside>

    <main class="flex-1 flex flex-col min-w-0 bg-surface-white">
      <!-- Example uses Frappe UI v1+ `icon="lucide-*"` props; on 0.1.x render `<LucideMenu />` / `<LucidePlus />` inside slots -->
      <header class="h-12 px-4 lg:px-5 border-b border-outline-gray-1 flex items-center justify-between gap-2 lg:gap-4">
        <div class="flex items-center gap-2 min-w-0">
          <Button variant="ghost" icon="lucide-menu" aria-label="Open navigation" class="lg:hidden min-w-11 min-h-11" @click="openDrawer" />
          <Breadcrumbs :items="breadcrumbs" class="truncate" />
        </div>
        <div class="flex items-center gap-2 shrink-0">
          <Button variant="solid" icon-left="lucide-plus" @click="openCreate">
            New Record
          </Button>
        </div>
      </header>

      <div class="flex-1 flex min-h-0">
        <!-- Show one panel at a time below `lg` (supports 320px viewports); split side-by-side at `lg:` -->
        <section :class="selectedDoc ? 'hidden lg:block lg:w-1/2 lg:border-r lg:border-outline-gray-1' : 'w-full'" class="overflow-y-auto p-4 lg:p-5">
          <slot name="list" />
        </section>
        <section v-if="selectedDoc" class="fixed inset-0 lg:static lg:inset-auto z-40 lg:z-auto w-full lg:w-1/2 overflow-y-auto p-4 lg:p-5 bg-surface-gray-1">
          <slot name="detail" />
        </section>
      </div>
    </main>
  </div>
</template>
```

---

## 2. List + Filter + Action Bar Pattern

- **One primary action:** Keep a single `variant="solid"` button in the top-right header; place secondary actions in `Dropdown` or `variant="subtle"` buttons.
- **Lane alignment:** Give leading icons, status `Badge`s, and trailing action buttons fixed-width `shrink-0` slots so rows align vertically across 3+ items.
- **All 4 data states:** Always render `<LoadingIndicator />`, `<ErrorMessage />`, a clear empty state with a primary CTA, and the populated `<ListView />`.

---

## 3. Detail Panel & Activity Feed Pattern

- **Surfaces over boxes:** Use whitespace (`gap-4`, `p-5`) and subtle `border-outline-gray-1` dividers rather than nesting bordered cards inside bordered cards.
- **Header + Metadata + Tabs:**
  - Top row: Title, status `Badge`, and primary action / `Dropdown`.
  - Secondary row: Compact key-value metadata (`text-ink-gray-5` labels, `text-ink-gray-8` values).
  - Body: `Tabs` (`Details`, `Activity`, `Files`) to avoid long scrolling walls.

---

## 4. Layout Variations

- **Full-width detail (no split):** Use `max-w-4xl mx-auto py-6 px-4` with `<Breadcrumbs>` for complex forms or settings pages.
- **Three-column layout:** Folders/Views (`w-48`) | Item List (`w-80`) | Content (`flex-1`) for inbox/messaging apps.
- **Dashboard grid:** KPI row (`grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4`) above a `grid-cols-1 lg:grid-cols-3 gap-6` main/sidebar split (`lg:col-span-2` + `lg:col-span-1`), using `bg-surface-cards` and `border-outline-gray-1`.
