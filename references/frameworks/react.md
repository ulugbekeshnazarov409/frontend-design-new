# React 19 — Hooks, Effects & Patterns Reference

React 19-accurate (Compiler stable). The mindset: **most "effects" are bugs, derive in render, push state down, and let the Compiler handle memoization.**

## 1. Which hook when

| Need | Use | Not |
|---|---|---|
| Local UI state | `useState` | a ref, an effect-synced mirror |
| State whose next value depends on prior / complex transitions | `useReducer` | nested `useState` soup |
| Value derived from props/state | **compute in render** | `useState`+`useEffect` |
| Persist a mutable value without re-render (DOM node, timer id, latest-value) | `useRef` | `useState` |
| Read context | `use(Context)` (or `useContext`) | prop drilling |
| Expensive pure recompute (Compiler off) | `useMemo` | premature, with Compiler on |
| Stable callback identity (Compiler off) | `useCallback` | by default |
| Subscribe to an external/browser store | `useSyncExternalStore` | `useEffect`+`useState` |
| Run code after paint for an **external system** (non-React) | `useEffect` | for data derivation |
| Measure/mutate DOM before paint (avoid flicker) | `useLayoutEffect` | for data fetching |
| Read a resource/promise/context conditionally | `use()` | — (new in 19) |
| Form submit + pending + result | `useActionState` | manual loading booleans |
| Pending UI for a transition / action | `useTransition` / `useFormStatus` | manual flags |
| Optimistic UI before server confirms | `useOptimistic` | manual rollback logic |
| Stable unique id for a11y | `useId` | random/index ids |

## 2. You might not need an Effect

Effects are for synchronizing with **systems outside React** (DOM APIs, subscriptions, network not tied to render). Almost everything else is a smell.

- **Transforming data for render → do it in render.** `const fullName = first + ' ' + last` — no effect, no state.
- **Expensive transform → `useMemo`** (Compiler-off), still in render — not an effect.
- **Responding to an event → put it in the event handler**, not an effect watching state.
- **Resetting state when a prop changes → `key` prop** to remount, not effect+setState.
- **Adjusting some state when a prop changes → compute during render** (or store the "previous prop" pattern), don't mirror with effect.
- **Subscribing to a store → `useSyncExternalStore`**, not effect+setState.
- **Fetching for a Server Component → fetch on the server** (see `nextjs.md`); for client, prefer a data library (React Query/SWR) which handles race conditions an effect won't.

If you keep an effect, it must: have a correct dependency array, clean up (return a teardown), and tolerate double-invocation in StrictMode.

## 3. React 19 specifics

- **`ref` is a prop.** `forwardRef` is no longer needed:
  ```tsx
  function Input({ ref, ...props }: { ref?: React.Ref<HTMLInputElement> } & React.ComponentProps<'input'>) {
    return <input ref={ref} {...props} />
  }
  ```
- **`use(promise)` / `use(context)`** — reads a resource; unlike hooks it may be called conditionally and inside loops. Pair a thrown promise with `<Suspense>`. Don't create the promise in render on every pass — pass a stable/cached one (or from a Server Component).
- **`useActionState`** — wires a form action to pending + returned state:
  ```tsx
  const [state, formAction, isPending] = useActionState(updateName, { error: null })
  return <form action={formAction}><input name="name" />{state.error && <p>{state.error}</p>}</form>
  ```
  `action` runs the server action (see `nextjs.md` §Server Actions). Works progressively without JS.
- **`useFormStatus`** — child of a `<form>` reads parent submit status (`pending`) without prop drilling. Must be in a component **rendered inside** the form.
- **`useOptimistic`** — show the expected result instantly, auto-reverts if the action throws:
  ```tsx
  const [optimistic, addOptimistic] = useOptimistic(messages, (s, m) => [...s, { ...m, sending: true }])
  ```
- **Document metadata, `<title>`, `<link>`, `<meta>`** can be rendered anywhere and hoist to `<head>` (but in Next, prefer the Metadata API — `nextjs.md`).
- **`ref` cleanup**: a ref callback may now return a cleanup function.

## 4. React Compiler

With the Compiler on (stable in 19), it auto-memoizes components and values. Consequence:

- **Write straightforward code.** Drop most `useMemo` / `useCallback` / `React.memo` — the Compiler inserts equivalent memoization.
- Keep them only as **deliberate escape hatches** (a genuinely expensive computation you want guaranteed, or interop with non-Compiler code).
- The Compiler only optimizes code that follows the **Rules of React** (pure render, no mutation of props/state, hooks at top level). Breaking purity silently opts a component out.
- Don't hand-fight it — verify with the ESLint `eslint-plugin-react-hooks` (Compiler rules) rather than scattering memos.

## 5. Custom hooks

- Extract a hook when **stateful logic** repeats (not just JSX). Name `useThing`.
- A custom hook is just a function calling hooks — same Rules of React apply (top-level calls, stable order).
- Return a **stable shape**: a tuple `[value, setter]` for one-concern, or an object for many. Memoize the returned object only if it's consumed in a dependency array (Compiler-off).
- Keep hooks **single-purpose and composable** (`useDebouncedValue`, `useMediaQuery`, `useLocalStorage`) rather than one mega-hook.
- Side-effect hooks must clean up.

```tsx
function useDebouncedValue<T>(value: T, delay = 300) {
  const [debounced, setDebounced] = useState(value)
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay)
    return () => clearTimeout(id)
  }, [value, delay])
  return debounced
}
```

## 6. Component patterns

- **Composition over configuration.** Accept `children`/slots instead of growing a prop matrix. (shadcn `asChild` — see `shadcn.md`.)
- **Lift state only as far as needed**, then push back down; colocate state with the leaf that uses it to cut re-renders and client JS.
- **Controlled vs uncontrolled** — pick one per input; don't flip between `value` and `defaultValue`.
- **Discriminated-union props** for variant components so impossible combos won't typecheck (see `architecture.md` §6).
- **Server Components by default**, `"use client"` only at interactive leaves; a Server Component can be passed as `children` *through* a client component and stays on the server (see `nextjs.md`).

## Gotchas

- Creating a new promise/object in render and passing to `use()`/deps re-triggers every render — memoize or hoist it.
- `useState(expensiveInit())` calls the initializer **every render**; pass the function: `useState(() => expensiveInit())`.
- StrictMode double-invokes effects/renders in dev — your effects must be idempotent; this surfaces missing cleanups.
- `useLayoutEffect` runs before paint and blocks it — only for measurement/flicker-prevention, never data fetching; warns during SSR.
- With the Compiler on, sprinkling `useMemo`/`useCallback` is mostly noise and can hide real perf issues — trust the Compiler, measure before optimizing.
- `useFormStatus` returns default (not-pending) unless the component is rendered **inside** the `<form>` it reports on.
