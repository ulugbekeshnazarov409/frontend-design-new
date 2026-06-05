# Architecture, Performance & Accessibility — Production Reference

Feature-based structure (bulletproof-react), one-directional imports, Core Web Vitals, WCAG AA, and TypeScript discipline. The throughline: **constrain the import graph so the app stays changeable, ship the least client JS, make illegal states unrepresentable.**

## 1. Folder structure

```
src/
  app/                      # ROUTING ONLY — page/layout/loading/error/route, route groups, _private
    (marketing)/  (app)/    # route groups: scoped layouts, omitted from URL
    layout.tsx  page.tsx  globals.css
  features/<feature>/       # the bulk of the app, one folder per domain concept
    api/                    # queries, server actions, fetchers for this feature
    components/             # feature-specific components (not shared)
    hooks/  stores/  types/  utils/
    index.ts                # PUBLIC SURFACE — the only thing other code may import
  components/
    ui/                     # shadcn primitives + design-system atoms
    layout/                 # app shell: header, sidebar, footer
  hooks/                    # truly shared hooks
  lib/                      # third-party clients + wrappers (db, auth, stripe, fetch)
  config/                   # env, constants, feature flags
  types/                    # global/shared types
  utils/                    # pure shared helpers
  styles/                   # globals, tokens (if not in globals.css)
```

`app/` is a thin routing shell that composes from `features/*`. A route file should be a few lines: fetch in the Server Component, render a feature component.

## 2. Unidirectional imports (the load-bearing rule)

Code flows **one way**: `shared → features → app`.

- `app/` may import from `features/*` and shared (`components`, `lib`, `hooks`, …).
- `features/*` may import from shared, **never from `app/`, never from another feature.**
- shared (`components/ui`, `lib`, `utils`, …) imports only from other shared — never from `features` or `app`.
- Import a feature only through its `index.ts` barrel, never deep paths.

Enforce with ESLint `import/no-restricted-paths`:
```js
// eslint.config.js (flat) — rules entry
'import/no-restricted-paths': ['error', { zones: [
  { target: './src/features', from: './src/app' },
  // each feature can't import another feature:
  { target: './src/features/a', from: './src/features/!(a)/**' },
  { target: './src/components', from: './src/features' },
  { target: './src/lib', from: ['./src/features', './src/app'] },
]}]
```
Cross-feature need? Lift the shared part up to `components`/`lib`/`hooks`, or compose both features in `app/`. Two features importing each other is the #1 source of architecture rot.

## 3. Clean code

- **Colocate, then promote.** Start code inside the feature; move to shared only on the 2nd–3rd real reuse, not preemptively. (See `/extract`-style consolidation: 3+ uses ⇒ token/primitive.)
- **Barrel discipline.** Only `index.ts` per feature. Don't barrel shared `ui` if it hurts tree-shaking; import primitives directly.
- **Naming.** Components `PascalCase.tsx`; hooks `useX.ts`; everything else `kebab-case`. Folders kebab-case.
- **One component per file** for anything exported; tiny private subcomponents may share a file.
- **Server/client split is structural**, not just a directive — keep `"use client"` leaves small and separate from server data files.

## 4. Core Web Vitals

Targets (75th percentile, field data): **LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1.**

| Metric | What it measures | Biggest levers |
|---|---|---|
| **LCP** | largest element painted | optimize hero image (`next/image` `priority`, modern format, right size), preconnect, SSR/RSC the above-fold, `next/font` (no FOUT), reduce render-blocking CSS/JS |
| **INP** | input → next paint responsiveness | **ship less client JS** (Server Components, push `"use client"` to leaves), break long tasks, avoid heavy synchronous handlers, debounce, virtualize long lists |
| **CLS** | unexpected layout shift | width/height (or `aspect-ratio`) on media, reserve space for ads/embeds, `next/font` `display:swap` with fallback metrics, never insert content above existing content |

INP is the one AI code routinely fails — by over-using `"use client"`. The single best perf move is the architecture in §2/§5 of `nextjs.md`: server by default, client at the leaf.

Other: avoid layout-property animation (see `animation.md`), lazy-load below-fold heavy components (`next/dynamic`), set `loading="lazy"` on non-LCP images.

## 5. Accessibility (WCAG 2.2 AA)

"**No ARIA beats bad ARIA.**" Reach for semantic HTML first.

- **Semantics:** `<button>` for actions, `<a href>` for navigation (never `<div onClick>`); `<nav>/<main>/<header>/<footer>`; `<ul>/<li>` for lists; native `<dialog>` over hand-rolled modals.
- **Headings:** exactly one `<h1>`; no skipped levels (h2→h4 is a bug); headings describe structure, not styled by level.
- **Names:** every input has a `<label>` (or `aria-label`); every icon-only button has an accessible name; images have `alt` (empty `alt=""` if decorative).
- **Focus:** visible `:focus-visible` ring meeting **3:1** contrast; logical tab order; trap focus in open modal and **restore focus to the trigger on close**; skip-to-content link.
- **Contrast:** body text **4.5:1**, large/UI text & graphics **3:1**.
- **Motion:** gate non-essential animation behind `prefers-reduced-motion` (see `animation.md`).
- **Keyboard:** everything operable without a mouse; Esc closes overlays; arrow keys for composite widgets (menus, tabs) — let Radix/shadcn handle this rather than rolling your own.
- **Live regions:** `aria-live="polite"` for async status (toasts, form results).

## 6. TypeScript discipline

- `strict: true`; **no `any`** (use `unknown` + narrowing). No non-null `!` unless provably safe.
- **Make illegal states unrepresentable** — discriminated unions over boolean soup:
  ```ts
  type Fetch<T> =
    | { status: 'idle' }
    | { status: 'loading' }
    | { status: 'error'; error: Error }
    | { status: 'success'; data: T }   // data exists ONLY when success
  ```
- **Derive, don't duplicate.** `type Props = ComponentProps<typeof Button>`; `as const` + `typeof`/`keyof` for literal sets; infer from zod (`z.infer`) so the schema is the single source of truth.
- **`satisfies`** to type-check a literal while keeping its narrow type:
  ```ts
  const routes = { home: '/', app: '/app' } satisfies Record<string, Route>
  ```
- Type the **boundary** (props, API responses, env). Let inference handle the interior.
- Prefer `type` for unions/props; `interface` only when you need declaration merging.

## Gotchas

- ESLint zones use **path globs** — a missing `from`/`target` silently lets violations through; test by writing a deliberate bad import and confirming it errors.
- Barrel `index.ts` re-exporting everything can defeat tree-shaking and create import cycles; keep barrels to the feature's true public API.
- `next/image` without `width`/`height` (or `fill` + sized parent) causes CLS — always size it.
- A `"use client"` in a shared barrel poisons every consumer; keep client components out of shared barrels or import them directly.
- `strict` is necessary but not sufficient — `any` from an untyped dependency leaks; type the wrapper in `lib/`.
