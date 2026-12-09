# UI State Mapping & Visual Verification

Never sign off on a UI change after checking only the happy path in light mode.
Verify every screen across its full state machine, theme modes, and viewports.

---

## 1. Explicit State Machines Over Loose Flags

Avoid scattering independent booleans (`isLoading`, `hasError`, `isEmpty`,
`isModalOpen`) that can contradict each other. Model each screen or flow as
explicit states:

- `loading` — initial fetch in progress (show `<LoadingIndicator />` or skeleton)
- `empty` — fetch succeeded with zero records (show clear empty state + primary action)
- `populated` — records rendered cleanly
- `error` — API failed (show `<ErrorMessage />` + retry button; never swallow errors silently)
- `submitting` — mutation in flight (disable primary action, show `loading` prop on `<Button>`)
- `permission_denied` — 403 / unauthorized state (clear message, no broken empty shell)

Flag any view where loose flags can produce impossible combinations (e.g. showing
an empty-state banner while `loading` is still true).

---

## 2. Visual Verification Matrix

Check every new or modified screen across:

| Axis | What to Verify |
|------|----------------|
| **Theme** | Light mode AND Dark mode (`[data-theme="dark"]`) — no invisible text, harsh white boxes, or broken contrast |
| **Viewport** | Desktop (e.g. `1440×900`) AND Mobile/Tablet (`375×812` / `768×1024`) — no horizontal overflow or clipped buttons |
| **Data States** | `loading`, `empty`, `populated`, `error`, `submitting` |
| **Keyboard / Focus** | Tab order, visible focus rings in both themes, `Escape` closes dialogs/popovers |

---

## 3. Playwright State Capture Workflow

When running E2E or visual QA with Playwright:

1. **Isolate each flow** in a clean signed-in page/context so test records don't leak across screens.
2. **Capture `loading` and `error` states deterministically** by intercepting API routes (`page.route('**/api/**', ...)`):
   - Hold the request briefly to screenshot `loading`.
   - Abort or fulfill with `500` to screenshot `error` (keep failing until released if the client retries).
3. **Assert target state before screenshotting:** Wait for a state-specific selector (`expect(locator).toBeVisible()`) before capturing, so the screenshot never shows the previous state.
4. **Inspect every captured screenshot** for spacing, typography, contrast, lane alignment, clipping, and dark-mode compliance before marking the UI complete.
