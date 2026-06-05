# Angular (17+) — Production Reference

Modern Angular: **standalone components** (no NgModules), **signals** reactivity, the **new control-flow** syntax (`@if`/`@for`/`@switch`), and **SSR/hydration** via `@angular/ssr`. Covers v17→v20-era APIs. Batteries-included, TypeScript-first, great for large enterprise apps. Design layer: `core/*`.

> When to choose: large team/app wanting an opinionated, typed, full framework (DI, router, forms, HTTP built in). Heavier than Svelte/Vue; not ideal for tiny marketing sites (use Astro).

## 1. Scaffold

```bash
npm i -g @angular/cli
ng new my-app --standalone --routing --ssr --style=css
cd my-app
ng add @angular/ssr        # if not chosen at create (SSR + hydration)
# Tailwind v4: install + @import "tailwindcss" in styles.css (core/tailwind.md)
```
Standalone is the default. `bootstrapApplication(App, { providers: [...] })` in `main.ts`; no `AppModule`.

## 2. Components & control flow

```ts
@Component({
  selector: 'app-counter',
  standalone: true,
  imports: [/* other standalone components, pipes, directives */],
  template: `
    @if (count() > 0) { <p>{{ count() }} × 2 = {{ doubled() }}</p> }
    @for (item of items(); track item.id) { <li>{{ item.name }}</li> } @empty { <li>none</li> }
    <button (click)="inc()">+</button>`,
})
export class Counter {
  count = signal(0)                          // writable signal
  doubled = computed(() => this.count() * 2) // derived
  items = input.required<Item[]>()           // signal input (replaces @Input)
  saved = output<string>()                   // (replaces @Output EventEmitter)
  constructor() { effect(() => console.log(this.count())) }
  inc() { this.count.update(n => n + 1) }
}
```
- **Signals:** `signal()` (read with `()`, set with `.set()`/`.update()`), `computed()`, `effect()`. Prefer signals over RxJS for component state; `toSignal()`/`toObservable()` bridge to RxJS.
- **`@if/@for/@switch`** replace `*ngIf`/`*ngFor` — `@for` **requires `track`**. `@defer` lazy-loads blocks on viewport/idle/interaction.
- Inputs/outputs: `input()`, `input.required()`, `output()`, `model()` (two-way). Inject deps with `inject(Service)` (preferred over constructor params).
- `ChangeDetectionStrategy.OnPush` + signals = minimal re-render; zoneless is emerging (`provideExperimentalZonelessChangeDetection`).

## 3. Routing & data

```ts
// app.routes.ts
export const routes: Routes = [
  { path: 'users/:id', loadComponent: () => import('./user/user').then(m => m.User),
    resolve: { user: userResolver } },
]
```
- Lazy routes via `loadComponent`/`loadChildren`. Params: `withComponentInputBinding()` binds route params straight to signal `input()`s.
- **Data:** `HttpClient` (provide with `provideHttpClient(withFetch())`); call in a resolver or a service, expose as signal via `toSignal(http.get(...))`. SSR uses `withFetch()` + transfer-state to avoid double fetch.
- SEO/meta: `Title`/`Meta` services; SSR renders real HTML.

## 4. State

- Local: signals in the component. Shared: a `@Injectable({ providedIn: 'root' })` service holding signals (idiomatic). For complex global state: **NgRx SignalStore** (signal-based) or classic NgRx/RxJS. DI is the backbone — provide at root or route level.

## 5. Styling & components

Component styles are **view-encapsulated** (scoped) by default. Tailwind v4 (`core/tailwind.md`). Component kits: **Angular Material** (+ CDK for headless behaviors/overlays/a11y), **Spartan/ui** (shadcn-style for Angular), **PrimeNG**. Tokens/dark/motion: `core/*`.

## 6. Performance & a11y

- `@defer` for below-the-fold/heavy components; lazy routes keep bundles small; OnPush + signals cut change-detection cost (a common Angular INP issue).
- `NgOptimizedImage` (`ngSrc`) for LCP/CLS. SSR + hydration for fast first paint + SEO; incremental hydration (`@defer (hydrate)`) in recent versions.
- Angular Material CDK gives accessible overlays/focus-trap/live-announcer — use it instead of hand-rolling.
- CWV/TS: `core/architecture.md`.

## Gotchas

- **Read signals as functions:** `count()` not `count` in templates/TS — forgetting the call is the top mistake; setting is `.set()/.update()`, never `count() = x`.
- `@for` **must** have `track` or it errors / re-renders everything — use a stable id.
- Don't call `effect()` to derive state — use `computed()`; `effect` is for side effects and can't set signals it reads (loop guard).
- Standalone: every component/pipe/directive used in a template must be in the component's `imports` — missing import = template error.
- SSR: avoid direct `window`/`document` access in components (breaks server render) — guard with `isPlatformBrowser` or use `afterNextRender()`.
- Provide `HttpClient` with `withFetch()` for SSR + transfer-state; classic XHR double-fetches on hydration.
