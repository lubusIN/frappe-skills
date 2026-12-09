---
name: ui-patterns
description: Senior UI/UX design rules, Frappe app-shell patterns (CRM, Helpdesk, HRMS), and UI state verification for custom Frappe applications. Use when designing screens, reviewing layout/polish, or verifying UI states.
---

# Frappe UI Patterns & Design Rules

Design Frappe interfaces with senior design restraint — clarity, hierarchy,
and purpose over assembling parts from a component library.

*(For component props, Lucide icons, semantic tokens, and API composables, pair this with `frontend-development`. For standard Desk Form/List scripts, use `desk-customization`.)*

## When to use

- Designing or reviewing screens, layouts, and navigation for a Frappe app
- Implementing CRM/Helpdesk/HRMS-style list, detail, or split-view shells
- Auditing UI polish, dark mode, spacing, typography, or state coverage

## Design Principles

1. **Restraint & minimalism:** Fewer, sharper elements. When choosing between adding and removing, default to removal. Whitespace is a feature.
2. **Information on surfaces, not in boxes:** Use layout, whitespace, and subtle `border-outline-gray-1` dividers instead of wrapping every group in bordered cards and shadows.
3. **One primary action per page:** One `variant="solid"` primary CTA; keep secondary actions `subtle`, `outline`, `ghost`, or inside a `Dropdown`.
4. **Clarity over decoration:** Productivity apps optimize for rapid comprehension — avoid heavy gradients, unnecessary shadows, and visual noise.
5. **Realistic content:** Use realistic domain names, numbers, and copy — never `lorem ipsum` or `"Item 1"`.

## Typography & Color

- **Scale & units:** Use `px` for font-size and line-height, `em` for letter-spacing. Avoid text `<= 12px` except in dense data tables or all-caps labels; below `16px`, bias toward higher contrast.
- **Hierarchy:** Tight leading for single-line headings/labels; relaxed leading for body paragraphs. Use muted text (`text-ink-gray-5`) sparingly so everything reads at a glance.
- **Semantic tokens only:** Use Frappe UI tokens (`bg-surface-*`, `text-ink-*`, `border-outline-*`) so light and dark themes (`[data-theme="dark"]`) work automatically. Let real content (badges, status, charts) bring the color.

## Layout Mechanics

- **Flexbox / Grid + `gap` + `padding`:** Avoid sibling margins for spacing in generated markup.
- **Vertical lane alignment:** In repeated rows (lists, tables, sidebars), give leading icons, status badges, and trailing actions fixed-width `shrink-0` slots — even when empty in some rows. Verify vertical lanes align across 3+ rows.
- **Lucide icons only:** Use `lucide-*` icons (via `frappe-ui` props or `<span class="lucide-... size-4" />`). Never use emojis as UI icons.

## Optional Tweak Panel (For New UI Explorations)

When scaffolding a new layout or exploring design directions, include a compact
floating **Tweak panel** docked at the bottom-right so reviewers can toggle real
architectural variations live (e.g. Density: `Compact` / `Relaxed`, Layout:
`Card` / `Flush`) rather than cosmetic theme swaps.

## Design Review Checklist (Run Before Finishing)

Evaluate each dimension and fix issues before moving on:

- [ ] **Spacing:** Even rhythm, no cramped groups or unintentional dead zones
- [ ] **Typography:** Readable sizes, proper line-height, clear heading/body/caption hierarchy
- [ ] **Contrast:** Legible text and focus rings in both light and dark themes
- [ ] **Alignment:** Shared vertical lanes across repeated rows; icons/actions don't drift
- [ ] **Fit:** No clipped text, horizontal overflow, or awkward empty gaps
- [ ] **States:** `loading`, `empty`, `populated`, `error`, and `submitting` all verified — see [references/ui-states-verification.md](references/ui-states-verification.md)

## References

- [references/app-shells.md](references/app-shells.md) — Frappe app shells, sidebars, split views & list/detail patterns
- [references/ui-states-verification.md](references/ui-states-verification.md) — State-machine mapping & Playwright visual verification
