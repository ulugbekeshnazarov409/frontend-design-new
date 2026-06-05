# React SPA (Vite) — Production Reference

A client-rendered React app with **Vite** — no metaframework. Use when you want a pure SPA (dashboard behind auth, internal tool, embedded widget) and don't need SSR/SEO. Pairs with **TanStack Router** (type-safe routing) + **TanStack Query** (server state). For the React language itself (hooks, React 19, Compiler) see `frameworks/react.md`; for design, see `core/*`.

> When to choose: app shell behind login, SEO irrelevant, want minimal infra and instant HMR. If you need SSR/SEO/streaming, prefer `nextjs.md`, `remix.md`, or `tanstack-start.md`.

## 1. Scaffold

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app && npm i
npm i @tanstack/react-router @tanstack/react-query
# Tailwind v4 via the Vite plugin (see core/tailwind.md):
npm i tailwindcss @tailwindcss/vite
```
```ts
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'
export default defineConfig({ plugins: [react(), tailwindcss()] })
```
```css
/* src/index.css */
@import "tailwindcss";
```
`@vitejs/plugin-react-swc` is a faster alternative to Babel for the React plugin.

## 2. Routing — TanStack Router (type-safe)

File-based (via plugin) or code-based. Code-based, minimal:
```tsx
import { createRouter, createRoute, createRootRoute, RouterProvider, Outlet, Link } from '@tanstack/react-router'

const rootRoute = createRootRoute({ component: () => (<><nav><Link to="/">Home</Link></nav><Outlet /></>) })
const indexRoute = createRoute({ getParentRoute: () => rootRoute, path: '/', component: Home })
const router = createRouter({ routeTree: rootRoute.addChildren([indexRoute]) })
declare module '@tanstack/react-router' { interface Register { router: typeof router } }

createRoot(document.getElementById('root')!).render(<RouterProvider router={router} />)
```
- **Type-safe params/search:** `useParams`, `useSearch` are fully typed; validate search with `validateSearch: (s) => schema.parse(s)`.
- Loaders: `loader: () => queryClient.ensureQueryData(...)` to integrate with Query.
- Alternative: `react-router` v7 in library mode (see `remix.md` — same router).

## 3. Server state — TanStack Query

In an SPA there is no server render; **all data is client-fetched**. Don't manage server data in `useState`/`useEffect` — use Query (cache, dedupe, retries, race-safety).
```tsx
const { data, isPending, error } = useQuery({ queryKey: ['user', id], queryFn: () => api.getUser(id) })
const mutation = useMutation({ mutationFn: api.save, onSuccess: () => qc.invalidateQueries({ queryKey: ['user'] }) })
```
Wrap the app in `<QueryClientProvider client={queryClient}>`. Use `staleTime` to cut refetches; `useSuspenseQuery` + `<Suspense>` for declarative loading.

## 4. Client/UI state

Local first (`useState`/`useReducer`). For shared client state use **Zustand** or **Jotai** (avoid Redux unless already invested); keep server state in Query, not the store. See `frameworks/react.md` for hook discipline and "you might not need an effect".

## 5. Styling

Tailwind v4 (`core/tailwind.md`) + shadcn/ui works in a Vite SPA — init with `npx shadcn@latest init -d` (it detects Vite; uses `@/` alias via `vite-tsconfig-paths`). See `components/shadcn.md`. Design tokens, dark mode, motion: `core/*`.

## 6. Performance & a11y

- **Code-split routes:** TanStack Router lazy routes / `React.lazy` + `<Suspense>` so initial JS stays small (the SPA's main perf risk is a giant bundle → poor INP/LCP).
- Vite splits per dynamic import automatically; inspect with `rollup-plugin-visualizer`.
- No SSR ⇒ **bad SEO and slow first paint for content sites** — don't use an SPA for marketing/blog (use Astro/Next). Add a prerender step (`vite-plugin-ssr`/`vike`) only if needed.
- A11y, CWV, TS discipline: `core/architecture.md`. Provide a real `<title>`/meta via `react-helmet-async` or router head management since there's no server.

## Gotchas

- **SEO:** an SPA ships an empty `<div id="root">` to crawlers — fine for apps, wrong for content. Don't pick this template for a public marketing site.
- **`useEffect` data fetching** races and double-fires in StrictMode — use TanStack Query instead (`frameworks/react.md` §2).
- Env vars must be prefixed **`VITE_`** and are **inlined into the client bundle** — never put secrets there.
- SPA routing needs a host fallback to `index.html` (configure on Netlify/Vercel/static host) or deep links 404.
- Don't store server data in Zustand/Redux — it desyncs; Query owns server state, the store owns UI state.
