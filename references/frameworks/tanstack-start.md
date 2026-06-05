# TanStack Start — Production Reference

Full-stack React framework on **TanStack Router** + **Vite** + **Nitro** (Vinxi). Headline: **end-to-end type-safe** routing, search params, and **server functions** (`createServerFn`), with SSR/streaming. Use when you want Next-class capability but Router-grade type safety and a Vite DX. For React language see `frameworks/react.md`; design `core/*`.

> Status: 1.0-track, APIs current as of mid-2026 — verify at build time, it moves fast. When to choose: you love TanStack Router/Query and want type-safe server fns + SSR. For the largest ecosystem/RSC, `nextjs.md`; for web-platform forms model, `remix.md`.

## 1. Scaffold

```bash
npm create @tanstack/start@latest         # or: npm create tsrouter-app@latest -- --template start
cd my-app && npm i
npm i @tanstack/react-query               # recommended for server cache
npx shadcn@latest init -d                 # Tailwind v4 + shadcn (core/*)
```
Vite-based; server via Nitro (deploy to Node, Vercel, Netlify, Workers, Bun).

## 2. Routing — file-based, type-safe

Routes in `app/routes/` (or `src/routes/`); the router plugin generates `routeTree.gen.ts`. Each route is `createFileRoute`:
```tsx
// app/routes/posts.$postId.tsx
export const Route = createFileRoute('/posts/$postId')({
  loader: ({ params }) => getPost({ data: params.postId }),   // calls a server fn
  component: Post,
})
function Post() {
  const post = Route.useLoaderData()
  const { postId } = Route.useParams()        // typed
  return <h1>{post.title}</h1>
}
```
- **`useParams`/`useSearch`/`useLoaderData` are fully typed** from the route definition. Validate search: `validateSearch: zodValidator(schema)`.
- `<Link to="/posts/$postId" params={{ postId }}>` is type-checked — invalid paths/params won't compile.
- Layouts via `__root.tsx` + pathless/`_layout` routes with `<Outlet />`.

## 3. Server functions (`createServerFn`)

RPC that runs only on the server, callable from loaders/components/events, fully typed both ways:
```tsx
import { createServerFn } from '@tanstack/react-start'
export const getPost = createServerFn({ method: 'GET' })
  .validator((id: string) => id)
  .handler(async ({ data: id }) => { return db.post.find(id) })   // server-only: db/secrets safe
```
- `.validator()` parses/validates input (use zod); `.handler()` runs server-side. Call it from a loader (above) or a mutation handler.
- Mutations: `method: 'POST'`; invalidate via `router.invalidate()` or TanStack Query.
- API routes: `createServerFileRoute` / route handlers for raw HTTP.

## 4. State

Server cache: **TanStack Query** (`ensureQueryData` in loaders, `useSuspenseQuery` in components) — first-class here. UI state: `useState`/Zustand (`frameworks/react.md`). Router search params are great typed app state for filters/pagination.

## 5. Styling

Tailwind v4 (Vite plugin) + shadcn — `core/tailwind.md`, `components/shadcn.md`. Tokens/dark/motion/a11y: `core/*`.

## 6. Performance & a11y

- SSR + streaming; per-route code splitting; `<Link preload="intent">` (default preloading on hover/viewport) makes nav feel instant.
- Type-safe search params reduce client state and refetch bugs.
- SEO: SSR + per-route head/meta via route `head`/`meta` options.
- CWV / a11y / TS: `core/architecture.md`.

## Gotchas

- **Fast-moving APIs** — `@tanstack/react-start` import paths and the create command have changed across versions; verify against current docs before scaffolding.
- `routeTree.gen.ts` is **generated** — don't edit it; it regenerates on dev/build (commit or gitignore consistently).
- Server functions are server-only — don't import db/secrets at module top level of a component; keep them inside `.handler()`.
- `createServerFn` input must go through `.validator()` to be typed and safe — unvalidated `data` is `unknown`.
- It's React 19 + Vite, **not** RSC-first like Next — mental model is loaders + server fns, not Server Components.
