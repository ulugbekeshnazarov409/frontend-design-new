# SolidJS + SolidStart — Production Reference

SolidJS: JSX like React but with **fine-grained reactivity** (signals) and **no virtual DOM** — the component function runs **once**, only the reactive reads update. **SolidStart** is its full-stack metaframework (SSR, file routing, server functions) on Vinxi/Nitro. Solid 1.9+. Design layer: `core/*`.

> When to choose: you want React-like JSX with top-tier runtime performance and true fine-grained updates. Smaller ecosystem than React. When to avoid: need the React ecosystem breadth → Next.

## 1. Scaffold

```bash
npm create solid@latest my-app        # choose SolidStart (SSR) or bare Solid+Vite
cd my-app && npm i
npm i tailwindcss @tailwindcss/vite   # Tailwind v4 (core/tailwind.md)
```

## 2. Reactivity — signals (component runs once!)

```tsx
import { createSignal, createMemo, createEffect, Show, For } from 'solid-js'

function Counter() {
  const [count, setCount] = createSignal(0)        // read: count(), set: setCount()
  const doubled = createMemo(() => count() * 2)     // derived
  createEffect(() => console.log(count()))          // tracks reads automatically
  return (
    <>
      <Show when={count() > 0}><p>{doubled()}</p></Show>
      <button onClick={() => setCount(c => c + 1)}>{count()}</button>
    </>
  )
}
```
- **The component body runs once.** Don't destructure props (breaks reactivity) — read `props.x` in JSX or use `splitProps`/`mergeProps`. There's no deps array; tracking is automatic on signal reads.
- Control flow uses components: **`<Show>`**, **`<For each={items()}>`** (keyed), `<Index>`, `<Switch>/<Match>` — not `.map()`/ternaries (those wouldn't be reactive).
- Stores for nested reactive state: `createStore()` (fine-grained on deep props). `createResource()` for async data.

## 3. Routing & data (SolidStart)

- **File routing** (`@solidjs/router`): `src/routes/users/[id].tsx`, `[...slug].tsx`. `<A>` for links, layouts via nested route files + `props.children`.
- **Server functions** — `"use server"` makes a function run server-only (db/secrets safe), callable from client:
  ```tsx
  const getUser = async (id: string) => { "use server"; return db.user.find(id) }
  ```
- **Data:** `createAsync(() => getUser(id))` + `<Suspense>`; `cache()`/`query()` to dedupe and revalidate; `action()` + `useSubmission` for mutations with progressive enhancement.
- API routes: `src/routes/api/*.ts` exporting `GET`/`POST`. SEO/meta: `@solidjs/meta` (`<Title>`, `<Meta>`). SSR by default in Start.

## 4. State

Local: `createSignal`/`createStore`. Shared: a signal/store exported from a module, or Context (`createContext`+`useContext`). Server data: `createAsync`+`cache` (don't duplicate into a store).

## 5. Styling & components

Tailwind v4 (`core/tailwind.md`). Component kits: **Solid UI** (shadcn-style), **Kobalte** (headless/accessible primitives — the Radix analog), **Park UI** (on Ark). Tokens/dark/motion/a11y: `core/*`.

## 6. Performance & a11y

- Fine-grained updates = excellent INP and tiny runtime; no reconciliation cost. Lazy routes/`lazy()` for code splitting.
- SolidStart SSR/streaming for SEO + fast first paint.
- A11y via Kobalte primitives; CWV/TS: `core/architecture.md`.

## Gotchas

- **Never destructure props** (`const { id } = props`) — it reads them once and kills reactivity; use `props.id` or `splitProps(props, ['id'])`.
- **Component bodies run once** — don't put per-render logic expecting re-execution; reactivity lives in JSX/effects/memos, not the function body.
- Use `<For>`/`<Show>`, **not** `array.map()`/`&&`/ternary for reactive lists/conditionals — plain JS expressions won't re-run.
- Signals are **getters**: `count()` to read, `count` is the function itself.
- `"use server"` functions are server-only — args are serialized; don't pass non-serializable values.
- Effects can't be used to derive state cheaply — use `createMemo`.
