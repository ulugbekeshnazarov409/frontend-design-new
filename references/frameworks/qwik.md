# Qwik + Qwik City — Production Reference

Qwik's differentiator is **resumability**: instead of hydrating (re-executing JS on load), it serializes app state into the HTML and **resumes** on the client, downloading handler code only on interaction. Result: **O(1) startup JS** regardless of app size — ideal for large content+commerce sites that must stay instant. **Qwik City** is the metaframework (routing, loaders, actions). Design layer: `core/*`.

> When to choose: large site where TTI/startup JS is the priority and you want lazy-everything by default. Smaller ecosystem; the `$` mental model is unusual. When to avoid: small simple site (Astro is simpler) or you need React's ecosystem (Next).

## 1. Scaffold

```bash
npm create qwik@latest          # choose Qwik City + adapter
cd my-app && npm i
npm run qwik add tailwind       # Tailwind v4 (core/tailwind.md)
```

## 2. Components & the `$` boundary

```tsx
import { component$, useSignal, useComputed$, useTask$ } from '@builder.io/qwik'

export const Counter = component$(() => {
  const count = useSignal(0)                          // .value to read/write
  const doubled = useComputed$(() => count.value * 2)
  useTask$(({ track }) => { track(() => count.value); /* runs on change */ })
  return <button onClick$={() => count.value++}>{count.value} / {doubled.value}</button>
})
```
- **`$` = a lazy-loadable boundary.** `component$`, `onClick$`, `useTask$`, `routeLoader$` — Qwik code-splits at every `$` and downloads it only when needed. This is what enables resumability.
- State: `useSignal()` (`.value`), `useStore()` (reactive object, deep). `useComputed$` for derived; `useTask$` for side effects (runs server+client), `useVisibleTask$` for browser-only (use sparingly — it eagerly runs).
- Reads inside JSX auto-subscribe; outside JSX use `track()`.

## 3. Routing & data (Qwik City)

- **File routing:** `src/routes/**/index.tsx`; `[id]/` param, `[...slug]/` catch-all; `layout.tsx` wraps with `<Slot />`. `<Link>` for nav.
- **Loaders** (server-only data, runs before render):
  ```tsx
  export const useUser = routeLoader$(async ({ params }) => db.user.find(params.id))  // server-only
  // in component: const user = useUser(); user.value.name
  ```
- **Actions** (mutations from forms, progressive enhancement):
  ```tsx
  export const useSave = routeAction$(async (data, { params }) => { /* update */ }, zod$({ name: z.string() }))
  // <Form action={useSave()}> … </Form>
  ```
- API: `onGet`/`onPost` in a route, or `server$()` RPC functions. SEO/meta via `head` export or `<DocumentHead>`. SSR/SSG by default.

## 4. State

Local: `useSignal`/`useStore`. Shared across tree: `useContextProvider`/`useContext`. Server data: `routeLoader$` (don't duplicate). State passed across `$` boundaries must be **serializable** (Qwik serializes it into HTML).

## 5. Styling & components

Tailwind v4 (`npm run qwik add tailwind`, `core/tailwind.md`). Component kit: **Qwik UI** (headless + styled, shadcn-flavored). Scoped styles via `useStylesScoped$`. Tokens/dark/motion/a11y: `core/*`.

## 6. Performance & a11y

- **Near-zero startup JS** — handlers stream on interaction; best-in-class TTI for big sites. Don't reintroduce eager JS with `useVisibleTask$` everywhere.
- `<Image>` / image optimization for LCP/CLS; SSG content for instant TTFB.
- CWV/a11y/TS: `core/architecture.md`.

## Gotchas

- **Serialization boundary:** values captured across a `$` boundary must be serializable — no class instances, functions (wrap in `$()`), or DOM nodes; closures over non-serializable vars throw at build.
- **`.value`** is required for signals (`count.value`), like Vue refs — easy to forget.
- **`useVisibleTask$` is an escape hatch**, not the default — it eagerly executes on the client and undermines resumability; prefer `useTask$`/event handlers.
- Everything async-by-default via `$` — you can't synchronously call a `$`-wrapped function; it returns a QRL/promise.
- `routeLoader$`/`server$` run server-only — secrets safe there, not in component bodies.
- The resumability model is genuinely different from hydration frameworks — don't port React hydration patterns 1:1.
