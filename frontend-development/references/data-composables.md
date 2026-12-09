# Data Composables, API Linking & Auth Bootstrap

Connect your Vue 3 frontend to the Frappe backend using `frappe-ui` composables,
proper Vite proxying, CSRF protection, and session handling.

---

## 1. Modern Composables (Preferred)

Use Frappe UI's composables for reactive fetching, caching, loading/error state,
and DocType mutations:

### `useCall` — Whitelisted API Methods

```javascript
import { useCall } from 'frappe-ui'

const stats = useCall({
  url: 'my_app.api.dashboard.get_stats',
  params: { period: 'monthly' },
  immediate: true,
  onSuccess(data) {
    // Handle parsed message payload
  },
  onError(err) {
    // err.messages / err.exc_type available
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
import { useDoc, useNewDoc } from 'frappe-ui'

const doc = useDoc({
  doctype: 'ToDo',
  name: route.params.id,
  immediate: true,
})

// Mutate & call controller @frappe.whitelist() methods
doc.setValue.submit({ status: 'Closed' })
doc.call('mark_complete', { reason: 'done' })

const newTodo = useNewDoc({ doctype: 'ToDo' })
newTodo.submit({ description: 'Follow up with client' })
```

### `useDoctype` — DocType Metadata & Permissions

Use `useDoctype({ doctype: 'ToDo' })` to inspect field labels, options, and
permissions dynamically instead of hardcoding Select options or perm checks.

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

Use `frappe-ui/vite` (which configures `/api`, `/assets`, `/files`, `/socket.io`
proxying and build output automatically) or define an explicit proxy:

```javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import frappeui from 'frappe-ui/vite'

export default defineConfig({
  plugins: [
    frappeui({
      lucideIcons: true,
    }),
    vue(),
  ],
  server: {
    proxy: {
      '^/(app|api|assets|files|private|socket\\.io)': {
        target: 'http://mysite.localhost:8000',
        ws: true,
        changeOrigin: true,
      },
    },
  },
})
```

### Session & Auth Guard (Router)

Verify session state on app boot and handle 401/403 cleanly:

- Fetch current user (`frappe.auth.get_logged_user`) or read `window.frappe?.session?.user` / boot data.
- If `Guest`, redirect unauthenticated users to `/login?redirect-to=/my-app` (unless the route is explicitly public).
- Ensure POST/PUT/DELETE requests carry `X-Frappe-CSRF-Token` (handled automatically by `frappeRequest` when served from the same origin/proxy).

---

## 4. Realtime Updates (`socket.io`)

For live lists, notifications, or background-job progress:

```javascript
import { io } from 'socket.io-client'

const socket = io({ path: '/socket.io', withCredentials: true })
socket.on('my_app:record_updated', (payload) => {
  items.reload()
})
```

---

## 5. UI State Rules for Every API Call

Every component calling an API must handle all four states explicitly:

1. **Loading:** Show `<LoadingIndicator />` or skeleton (`resource.loading`).
2. **Error:** Render `<ErrorMessage :message="resource.error" />` with a retry action.
3. **Empty:** Render a clear empty state with a primary action when `data.length === 0`.
4. **Success:** Render the data view cleanly.
