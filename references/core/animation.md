# Motion — Production Reference (modern CSS first)

Animate with **taste and on the compositor**. Default to native CSS (`@starting-style`, scroll-driven animations, View Transitions) and only reach for a JS library (`motion`) when you need orchestration native CSS can't express. The rule that prevents most bad motion: **animate `transform`, `opacity`, `filter` only.**

## 1. Easing & duration tokens

Define easing as tokens (in Tailwind `@theme`, see `tailwind.md`) so motion is consistent:

```css
@theme {
  --ease-out-quart:   cubic-bezier(0.25, 1, 0.5, 1);    /* default UI decel */
  --ease-out-expo:    cubic-bezier(0.16, 1, 0.3, 1);    /* snappy, premium */
  --ease-in-out-quart:cubic-bezier(0.76, 0, 0.24, 1);   /* symmetric moves */
  --ease-overshoot:   cubic-bezier(0.34, 1.56, 0.64, 1);/* subtle pop — sparingly */
}
```

**Timing table** (feel, not rules):

| Interaction | Duration | Easing |
|---|---|---|
| Hover / focus / color | 100–150ms | `ease-out` |
| Button press, small toggle | 150–200ms | `ease-out-quart` |
| Dropdown / popover / tooltip in | 150–250ms | `ease-out-expo` |
| Dialog / sheet / drawer | 250–350ms | `ease-out-expo` |
| Page / large transition | 300–500ms | `ease-in-out-quart` |
| Exit animations | ~0.7× the enter | `ease-in` / `ease-in-quart` |

Enter fast-then-settle (`ease-out`); exit accelerates away (`ease-in`). Longer + bouncier reads cheap (see `slop.md` §motion rule 31).

## 2. What to animate (and what never)

- **Animate:** `transform` (translate/scale/rotate), `opacity`, `filter`, and modern interpolatable props (`clip-path`, `background-position`). These run on the compositor — no layout/paint.
- **Never animate for motion:** `width`, `height`, `top/left/right/bottom`, `margin`, `padding` — they trigger layout thrash and jank (`slop.md` rule 32). For size reveals use `transform: scale`, `grid-template-rows: 0fr → 1fr`, or `interpolate-size: allow-keywords` + `height: auto`.
- Add `will-change: transform` only just-in-time on elements about to animate; remove after. Don't leave it on everything.

## 3. Micro-interactions

```css
.btn {
  transition: transform 150ms var(--ease-out-quart), background-color 150ms var(--ease-out-quart);
}
.btn:hover  { transform: translateY(-1px); }
.btn:active { transform: translateY(0) scale(0.98); }
```
Keep them small and physical: 1–2px lifts, ≤0.98 press scale. No image hover scale/rotate (`slop.md` rule 33).

## 4. Entrance with `@starting-style` (zero JS, no flash)

`@starting-style` defines the **first** style an element has when it first renders / becomes shown — transition from it without a flash of the start state.

```css
.card {
  opacity: 1; transform: translateY(0);
  transition: opacity .3s var(--ease-out-expo), transform .3s var(--ease-out-expo);
}
@starting-style {
  .card { opacity: 0; transform: translateY(12px); }
}
```
For elements toggled via `display:none`/popover/dialog, also transition `display` and `overlay` using `transition-behavior: allow-discrete`:
```css
[popover] {
  opacity: 1; transition: opacity .25s, display .25s allow-discrete, overlay .25s allow-discrete;
}
@starting-style { [popover]:popover-open { opacity: 0; } }
```

## 5. Scroll-driven animations (native, no JS, no IntersectionObserver)

Two timelines: `scroll()` (progress through a scroll container) and `view()` (element's progress through the viewport). Replaces most reveal-on-scroll JS.

```css
/* reveal as the element enters the viewport */
@keyframes reveal { from { opacity: 0; transform: translateY(16px); } to { opacity: 1; transform: none; } }
.reveal {
  animation: reveal linear both;
  animation-timeline: view();
  animation-range: entry 0% cover 35%;   /* start as it enters, finish 35% in */
}
```
```css
/* progress bar tied to page scroll */
.progress { transform-origin: left; animation: grow linear; animation-timeline: scroll(root block); }
@keyframes grow { from { transform: scaleX(0); } to { transform: scaleX(1); } }
```
Always pair with a reduced-motion fallback (§8). Chrome/Edge support is solid; in Firefox/Safari it degrades to the end-state (content still visible) — acceptable progressive enhancement.

## 6. View Transitions (morph between states/routes)

```css
@view-transition { navigation: auto; }   /* opt in to cross-document (MPA) transitions */
```
Same-document (SPA / React state):
```ts
document.startViewTransition(() => { /* DOM update, e.g. setState flush */ })
```
Shared-element morph: give both the old and new element the same `view-transition-name`:
```css
.hero-img { view-transition-name: hero; }   /* must be unique per snapshot */
```
In Next.js App Router, use the experimental `ViewTransition` support or wrap client navigations in `startViewTransition`. Customize via `::view-transition-old(name)` / `::view-transition-new(name)` pseudo-elements. Always behind reduced-motion.

## 7. `@property` for animatable custom properties

Registering a custom property gives it a type so it can be **interpolated** (plain CSS vars can't animate):
```css
@property --grad-angle { syntax: "<angle>"; inherits: false; initial-value: 0deg; }
.ring { background: conic-gradient(from var(--grad-angle), …); transition: --grad-angle .4s linear; }
.ring:hover { --grad-angle: 360deg; }
```
Enables animated gradients, counters, and gradient borders without JS.

## 8. Reduced motion (non-negotiable)

Gate every non-essential animation:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: .01ms !important; animation-iteration-count: 1 !important;
    transition-duration: .01ms !important; scroll-behavior: auto !important;
  }
}
```
Better: design the reduced state deliberately (instant or simple opacity) rather than nuking everything. In JS/`motion`, check `window.matchMedia('(prefers-reduced-motion: reduce)')` (see `react.md` for the `useMediaQuery` hook).

## 9. When to use a JS library (`motion` / motion.dev)

Native CSS covers entrances, hovers, scroll reveals, and route morphs. Reach for **`motion`** (the library formerly Framer Motion) when you need:
- **Layout/shared-element animation** across mount/unmount with `layout`/`layoutId` and `AnimatePresence` (exit animations React can't do natively).
- **Gesture-driven** physics (drag, spring follow), `useScroll`+`useTransform` parallax with JS values, staggered orchestration with dynamic timing.
- Spring-as-`linear()`: you can also export a spring to a CSS `linear()` easing for native-CSS spring feel without the runtime.

Keep it at the leaf, lazy-load (`LazyMotion`), and still honor reduced motion. Don't pull in a JS animation runtime for what `@starting-style` + `view()` already do.

## Gotchas

- Animating layout props (`width`/`height`/`top`/`margin`) is the most common jank source — use `transform` (`slop.md` rule 32).
- `@starting-style` only fires on **first render / display change**; it does nothing for already-mounted elements re-rendering.
- Transitioning `display`/`popover`/dialog needs `transition-behavior: allow-discrete` **and** the `@starting-style` block, or you get an abrupt pop.
- `view-transition-name` must be **unique** among elements captured in the same transition — duplicates throw / drop the morph.
- `@property` registered types are strict — an invalid `initial-value` makes the whole declaration invalid; match the `syntax`.
- Bounce/elastic/overshoot easing on UI chrome reads dated — reserve for genuinely physical objects (`slop.md` rule 31).
- Scroll-driven `view()`/`scroll()` lack full Firefox/Safari support — ensure the no-animation end-state leaves content visible.
- Forgetting reduced-motion is both an a11y failure (`architecture.md` §5) and a slop tell.
