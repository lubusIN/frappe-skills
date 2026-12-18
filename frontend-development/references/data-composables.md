# Data Composables, API Linking & Auth Bootstrap

Connect your Vue 3 frontend to the Frappe backend using `frappe-ui` composables,
proper Vite proxying, CSRF protection, and session handling.

---

## 1. Modern Composables (Preferred on Frappe v15+)

Use Frappe UI's composables on **Frappe v15+** (where API v2 is available) for
reactive fetching, caching, loading/error state, and DocType mutations. For
**Frappe v14**, use the resource APIs (`createResource`, `createListResource`,
`createDocumentResource`) in Section 2 instead, as API v2 routes are unavailable
on v14:

### `useCall` — Whitelisted API Methods

```javascript
import { useCall } from 'frappe-ui'

const stats = useCall({
  // useCall targets v2 endpoints (/api/v2/method/...) so data & onSuccess receive the result;
  // for v1 endpoints (/api/method/...), use createResource() / call() instead.
  url: '/api/v2/method/my_app.api.dashboard.get_stats',
  params: { period: 'monthly' },
  immediate: true,
  onSuccess(data) {
    // Handle parsed message payload
  },
  onError(err) {
    // FrappeResponseError v2 fields: err.message, err.type
    console.error(err.type, err.message)
  },
})

// Trigger or re-run with updated params
stats.submit({ period: 'weekly' })
```

### `useList` — DocType Lists, Filters & Pagination

```javascript
import { useList } from 'frappe-ui'

const items = useList({
  doctype: 'ToDo',
  fields: ['name', 'description', 'status', 'modified'],
  filters: { status: 'Open' },
  orderBy: 'modified desc',
  limit: 20,
  immediate: true,
})

// Reactive state: items.data, items.loading, items.error, items.hasNextPage
// Actions: items.next(), items.reload(), items.insert.submit(...), items.setValue.submit(...), items.delete.submit(...)
```

### `useDoc` & `useNewDoc` — Single Document & Creation

```javascript
// Frappe UI v1+ (supports both useDoc and useNewDoc)
import { useDoc, useNewDoc } from 'frappe-ui'

const doc = useDoc({
  doctype: 'Project Task', // Custom DocType controller defining `@frappe.whitelist() def mark_complete(self, reason=None): ...`
  name: () => route.params.id, // Getter keeps doc & setValue reactive on route reuse
  immediate: true,
  methods: {
    markComplete: 'mark_complete',
  },
})

// Mutate & submit configured controller @frappe.whitelist() method resources
doc.setValue.submit({ status: 'Closed' })
doc.markComplete.submit({ reason: 'done' })

const newTodo = useNewDoc('ToDo', {
  description: 'Follow up with client',
})
newTodo.submit()
```

```javascript
// Frappe UI 0.1.x (e.g. 0.1.132 — useDoc only; use createListResource().insert for creation)
import { createListResource, useDoc } from 'frappe-ui'

const todos = createListResource({ doctype: 'ToDo' })
todos.insert.submit({ description: 'Follow up with client' })
```

### DocType Metadata & Permissions

Fetch DocType metadata and permissions from Frappe's metadata endpoint
(e.g., `frappe.desk.form.load.getdoctype` or a dedicated app boot/metadata API)
instead of hardcoding `Select` options or permission checks in the frontend.

---

## 2. Legacy Resources (`createResource` / `createListResource` / `createDocumentResource`)

Older `frappe-ui` apps use `createResource`, `createListResource`, and
`createDocumentResource` with `setConfig('resourceFetcher', frappeRequest)` in
`main.js`. Keep existing code consistent with whichever API the app already
uses, and prefer `useCall` / `useList` / `useDoc` for new apps.

---

## 3. Vite Proxy, CSRF & Session Bootstrap

Never hardcode `http://localhost:8000` in API calls and never disable CSRF
(`ignore_csrf`) as a workaround.

### Vite Dev Proxy (`vite.config.js`)

Use `frappe-ui/vite` matching your installed `frappe-ui` version (on `0.1.x`
starters, configure `frappeProxy`, `jinjaBootData`, and `buildConfig.indexHtmlPath`,
or upgrade to `v1+` for `frontendRoute` / `lucideIcons`), and **always**
configure an explicit `/socket.io` proxy targeting Frappe's `socketio_port`:

```javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import frappeui from 'frappe-ui/vite'

export default defineConfig({
  plugins: [
    frappeui({
      // v0.1.x starter options (upgrade to frappe-ui v1+ for frontendRoute)
      lucideIcons: true,
      frappeProxy: true,
      jinjaBootData: true,
      buildConfig: {
        indexHtmlPath: '../my_app/www/my_app.html',
      },
    }),
    vue(),
  ],
  server: {
    // Serve Vite on the same hostname as the site (or validate incoming Origin before rewriting it)
    host: 'mysite.localhost',
    proxy: {
      '^/(app|api|assets|files|private)': {
        target: 'http://mysite.localhost:8000',
        changeOrigin: true,
      },
      '/socket.io': {
        target: 'http://mysite.localhost:9000', // Frappe's configured socketio_port
        ws: true,
        changeOrigin: true,
        headers: {
          // Serve Vite at mysite.localhost (above) or validate incoming Origin before rewriting it;
          // pass the canonical site name header when needed.
          'X-Frappe-Site-Name': 'mysite.localhost',
        },
      },
    },
  },
})
```

### Session & Auth Guard (Router)

Verify session state on app boot and handle 401/403 cleanly:

- Fetch current user (`frappe.auth.get_logged_user`) or read `window.frappe?.session?.user` / boot data.
- If `Guest`, redirect unauthenticated users to `/login?redirect-to=/my-app` (unless the route is explicitly public).
- Ensure POST/PUT/DELETE requests carry `X-Frappe-CSRF-Token`. In production, the page controller must set `no_cache = 1`, provide `csrf_token` in `context.boot` so the Vite plugin injects `window.csrf_token`, and clear any cached SPA page on rollout (`bench --site <site> clear-website-cache` or `frappe.website.utils.delete_page_cache(route)`) so session-specific boot data is never served to another visitor; in local Vite dev, call a whitelisted boot endpoint that reads `frappe.sessions.get_csrf_token()` **server-side** and sets `window.csrf_token` before protected writes (do not call `frappe.sessions.get_csrf_token` directly from the browser; same-origin proxying alone does not populate it).

---

## 4. Realtime Updates (`socket.io`)

For live lists, notifications, or background-job progress:

```javascript
import { io } from 'socket.io-client'

// Require boot data (window.sitename / frappe.boot.sitename) or VITE_SITE_NAME;
// only allow window.location.hostname when explicitly opted in (when Vite hostname matches the site name).
const siteName =
  window.sitename ||
  window.frappe?.boot?.sitename ||
  import.meta.env.VITE_SITE_NAME ||
  (import.meta.env.VITE_SITE_NAME_FROM_HOSTNAME === 'true' ? window.location.hostname : '')

if (!siteName) {
  throw new Error('Missing Frappe site name: set boot sitename or VITE_SITE_NAME before connecting Socket.IO')
}

const socket = io(`/${siteName}`, { path: '/socket.io', withCredentials: true })
socket.on('my_app:record_updated', (payload) => {
  items.reload()
})
```

---

## 5. UI State Rules for Every API Call

Every component calling an API must handle all four states explicitly:

1. **Loading:** Show `<LoadingIndicator />` or skeleton (`resource.loading`).
2. **Error:** Render untrusted server error strings as plain text (e.g. `<p class="text-sm text-ink-red-3">{{ errorText }}</p>`) or sanitize before passing to `<ErrorMessage :message="sanitizedError" />` (in `frappe-ui 0.1.132`, `ErrorMessage` uses `v-html`), alongside a retry action.
3. **Empty:** Render a clear empty state with a primary action when `data.length === 0`.
4. **Success:** Render the data view cleanly.
