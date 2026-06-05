# Remix / React Router v7 — Production Reference

Remix merged into **React Router v7** (framework mode). Server-rendered React with **nested routes + loaders/actions** and progressive enhancement: forms work without JS. Use for content+app hybrids, classic web apps, multi-page flows where the web platform (forms, fetch, cookies) is the model. For React language see `frameworks/react.md`; design layer `core/*`.

> Naming: "Remix v2" ≈ "React Router v7 framework mode" — same APIs (`@remix-run/*` → `react-router`). Code below uses RR7 imports; `@remix-run/*` is equivalent on v2.
> When to choose: you want loaders/actions + nested layouts + works-without-JS forms, on any runtime (Node, Workers, Deno). For RSC/streaming-first React, see `nextjs.md`; for type-safe file routes + server fns, `tanstack-start.md`.

## 1. Scaffold

```bash
npx create-react-router@latest my-app     # RR7 framework mode (formerly create-remix)
cd my-app && npm i
npx shadcn@latest init -d                  # Tailwind v4 + shadcn (core/tailwind.md, components/shadcn.md)
```
Config in `react-router.config.ts` (`ssr: true` default; `ssr:false` for SPA mode). Routes in `app/routes/` (file convention) or `app/routes.ts` (config routing).

## 2. Routing — nested, file-based

`app/routes/` flat-file convention: `users.tsx`, `users.$id.tsx` (param), `users._index.tsx`, `_layout.tsx` (pathless layout), `($lang).tsx` (optional). Dot = nesting; `$` = dynamic; `_` prefix = pathless. Parent renders `<Outlet />`; nested routes render into it and **load in parallel**.

## 3. Loaders & actions (the core model)

```tsx
// app/routes/users.$id.tsx
import type { Route } from './+types/users.$id'

export async function loader({ params }: Route.LoaderArgs) {
  const user = await db.user.find(params.id)   // runs ONLY on server
  if (!user) throw new Response('Not found', { status: 404 })
  return { user }
}
export async function action({ request, params }: Route.ActionArgs) {
  const form = await request.formData()
  await db.user.update(params.id, { name: String(form.get('name')) })
  return redirect(`/users/${params.id}`)
}
export default function User({ loaderData }: Route.ComponentProps) {
  return <Form method="post"><input name="name" defaultValue={loaderData.user.name} /><button>Save</button></Form>
}
```
- **`loader`** = GET data (server-only; secrets safe). Access via typed `loaderData`.
- **`action`** = mutations from `<Form>` (POST). After action, loaders **auto-revalidate** — UI stays fresh, no manual cache busting.
- **`<Form>` / `useFetcher`** progressively enhance: work without JS, get client nav when JS loads. `useFetcher` for non-navigation mutations (like, inline edit).
- Throw a `Response` for errors → nearest `ErrorBoundary` (export per route). `useNavigation()` for pending UI.
- Typegen: `Route.*` types come from `./+types/*` (run `npx react-router typegen` / dev does it).

## 4. State

Server state lives in loaders + revalidation — you rarely need a client cache. UI state: `useState`/`useReducer`, or Zustand for shared (`frameworks/react.md`). `useFetcher` covers optimistic UI (`fetcher.formData` while pending). Avoid duplicating loader data into a store.

## 5. Styling

Tailwind v4 + shadcn (`core/tailwind.md`, `components/shadcn.md`). Per-route CSS via `links` export or direct import. Tokens, dark mode, motion: `core/*`.

## 6. Performance & a11y

- Nested routes **load data in parallel** and code-split per route by default — fast nav.
- Use `<Link prefetch="intent">` to preload on hover. Stream slow data with `Suspense`/`Await` + deferred loader values.
- SSR ⇒ good SEO; set meta via the route `meta` export.
- CWV / a11y / TS: `core/architecture.md`. Forms are native `<form>` → accessible and resilient by default.

## Gotchas

- **Loaders/actions run on the server** — never import server-only code (db, secrets) into component modules; keep it inside `loader`/`action` or `.server.ts` files.
- Anything returned from a loader is **serialized** (JSON-ish) — no class instances/functions; Dates become strings (RR7 handles Date via turbo-stream, but be deliberate).
- Forgetting that **loaders auto-revalidate after actions** leads to redundant manual refetching — let the framework do it; use `shouldRevalidate` to opt out.
- `useFetcher` vs `<Form>`: use `<Form>` when you want navigation/URL change, `useFetcher` when you don't.
- SPA mode (`ssr:false`) drops loaders' server execution — only use if you truly want no server.
