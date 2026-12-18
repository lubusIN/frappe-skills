# Mobile & Responsive Patterns

Responsive layout patterns for Frappe UI apps, using semantic tokens
(`bg-surface-*`, `text-ink-*`, `border-outline-*`) and `lucide-*` icons.

---

## 1. Breakpoints & Touch Targets

Use Tailwind breakpoints (`sm` 640px, `md` 768px, `lg` 1024px, `xl` 1280px).
On mobile viewports (`< 768px`), keep interactive targets at least `44px`
(`min-h-11` / `size-11`) and avoid horizontal overflow.

---

## 2. Collapsible Sidebar + Mobile Drawer

```vue
<template>
  <div class="flex h-screen bg-surface-white text-ink-gray-9">
    <!-- Desktop sidebar -->
    <aside v-show="!isMobile" :inert="isMobile && sidebarOpen" class="w-56 shrink-0 border-r border-outline-gray-1 bg-surface-gray-1">
      <SidebarContent />
    </aside>

    <!-- Mobile drawer (use an accessible dialog/drawer or focus trap; background is inert while open, Escape calls closeDrawer) -->
    <div
      v-if="isMobile && sidebarOpen"
      ref="drawerRef"
      role="dialog"
      aria-modal="true"
      aria-label="Navigation menu"
      tabindex="-1"
      class="fixed inset-0 z-50 flex"
      @keydown.esc="closeDrawer"
      @keydown.tab="trapFocus"
    >
      <div class="fixed inset-0 bg-black/50" @click="closeDrawer" />
      <!-- Example uses Frappe UI v1+ `icon="lucide-*"` props; on 0.1.x use `<LucideX />` / `<LucideMenu />` inside slots -->
      <aside class="relative w-64 h-dvh max-h-screen overflow-y-auto bg-surface-white border-r border-outline-gray-1 shadow-xl">
        <Button
          variant="ghost"
          icon="lucide-x"
          aria-label="Close navigation"
          class="absolute top-2 right-2 min-w-11 min-h-11"
          @click="closeDrawer"
        />
        <SidebarContent />
      </aside>
    </div>

    <!-- Main area -->
    <div :inert="isMobile && sidebarOpen" class="flex-1 flex flex-col min-w-0">
      <header v-if="isMobile" class="h-12 px-4 border-b border-outline-gray-1 flex items-center gap-3">
        <Button
          ref="menuButtonRef"
          variant="ghost"
          icon="lucide-menu"
          aria-label="Open navigation"
          class="min-w-11 min-h-11"
          @click="openDrawer"
        />
        <span class="text-sm font-semibold truncate">{{ pageTitle }}</span>
      </header>
      <main class="flex-1 overflow-y-auto">
        <router-view />
      </main>
    </div>
  </div>
</template>

<script setup>
import { nextTick, ref, watch } from 'vue'
import { useMediaQuery } from '@vueuse/core'

const isMobile = useMediaQuery('(max-width: 1023px)')
const sidebarOpen = ref(false)
const drawerRef = ref(null)
const menuButtonRef = ref(null)

function getFocusableElements() {
  return Array.from(
    drawerRef.value?.querySelectorAll(
      'a[href], button:not([disabled]), input:not([disabled]), select:not([disabled]), textarea:not([disabled]), [tabindex]:not([tabindex="-1"])'
    ) || []
  ).filter((el) => el.offsetParent !== null)
}

watch(isMobile, (mobile) => {
  if (!mobile) sidebarOpen.value = false
})

watch([isMobile, sidebarOpen], async ([mobile, open]) => {
  if (mobile && open) {
    await nextTick()
    const focusables = getFocusableElements()
    ;(focusables[0] || drawerRef.value)?.focus()
  }
})

async function openDrawer() {
  sidebarOpen.value = true
}

async function closeDrawer() {
  sidebarOpen.value = false
  await nextTick() // Wait until :inert is removed from the main area
  menuButtonRef.value?.$el?.focus()
}

function trapFocus(e) {
  const focusables = getFocusableElements()
  if (!focusables.length) {
    e.preventDefault()
    drawerRef.value?.focus()
    return
  }
  const first = focusables[0]
  const last = focusables[focusables.length - 1]
  const active = document.activeElement
  if (e.shiftKey && (active === first || active === drawerRef.value)) {
    e.preventDefault()
    last.focus()
  } else if (!e.shiftKey && active === last) {
    e.preventDefault()
    first.focus()
  }
}
</script>
```

---

## 3. Mobile-First Split View (List → Full-Screen Detail)

- **Desktop (`lg:`):** Show `ListView` (`w-1/2`) beside `DetailPanel` (`w-1/2`).
- **Mobile (`< lg`):** Hide the list when `selectedDoc` is set (`hidden lg:block`), render `DetailPanel` full-screen on mobile with scrolling and desktop overrides (`fixed inset-0 lg:static lg:inset-auto z-40 lg:z-auto w-full lg:w-1/2 overflow-y-auto bg-surface-white`), and include a `lucide-arrow-left` back button to clear `selectedDoc`.

---

## 4. Responsive Tables & Filters

- **Tables → Cards:** Render `<ListView>` / table on `hidden md:block`, and compact surface cards (`md:hidden space-y-3`) on mobile.
- **Inline Filters → Filter Drawer/Dialog:** Keep search + 1–2 primary filters inline on `md:flex`, and collapse secondary filters behind a `Button` (`icon-left="lucide-filter"`) opening a mobile filter sheet/dialog on small screens.

---

## 5. Mobile Bottom Bar, Sheets & Safe Areas

- **Bottom action / nav bars:** Pad fixed bottom bars with `pb-[env(safe-area-inset-bottom)]` on `bg-surface-white border-t border-outline-gray-1` so iOS home indicators never overlap buttons.
- **Secondary actions on mobile:** Collapse multi-button desktop toolbars into a `Dropdown` or bottom action sheet on `< md` viewports.
- **Target viewports to test:** `375×667` / `390×844` (phones), `768×1024` (tablet), `1024×1366` (large tablet), `1440×900` (desktop).
