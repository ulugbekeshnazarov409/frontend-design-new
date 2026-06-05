# Tailwind CSS v4 — Production Reference

Tailwind v4 is **CSS-first**: configuration lives in CSS via `@theme`, not `tailwind.config.js`. Tokens are real CSS custom properties. This file covers install, tokens, dark mode, responsive/container queries, key utilities, and the v3→v4 migration traps.

## 1. Install (v4)

```bash
npm i tailwindcss @tailwindcss/postcss   # PostCSS path
# or the Vite plugin: npm i @tailwindcss/vite
```
```css
/* globals.css — the entire setup is one import */
@import "tailwindcss";
```
No `content` array, no `tailwind.config.js` needed — v4 auto-detects template files. In Next.js, `npx shadcn@latest init -t next -d` wires this for you (see `shadcn.md`).

## 2. Design tokens with `@theme`

`@theme` declares tokens **and** generates the matching utilities. A `--color-*` token both sets a CSS var and creates `bg-*`, `text-*`, `border-*`, etc.

```css
@import "tailwindcss";

@theme {
  /* color (oklch recommended — perceptually uniform, wide gamut) */
  --color-brand:     oklch(0.62 0.19 256);
  --color-brand-fg:  oklch(0.98 0 0);
  --color-surface:   oklch(0.99 0 0);

  /* radius / spacing / type */
  --radius-card: 1rem;
  --text-display: 3.5rem;
  --font-display: "Clash Display", ui-sans-serif, sans-serif;

  /* easing tokens (consumed by animation.md) */
  --ease-snappy:    cubic-bezier(0.16, 1, 0.3, 1);
  --ease-overshoot: cubic-bezier(0.34, 1.56, 0.64, 1);
}
```
Now `bg-brand`, `text-brand-fg`, `rounded-card`, `text-display`, `font-display`, `ease-snappy` all exist. **Components reference tokens, never raw hex/px** — this is what makes theming and dark mode work (see `slop.md` §theming).

- `@theme inline { … }` — emits the var value **inline** into utilities instead of referencing the var. Use when a token is built from another var (e.g. fonts wired by `next/font`) to avoid a self-referential `var()` loop (see Gotchas).
- Extend vs override: defining `--color-brand` adds to the palette; redefining a default key overrides it. `--color-*: initial` clears a whole namespace.
- Reference a token in arbitrary CSS: `var(--color-brand)`.

## 3. Dark mode

v4 has no `darkMode` config key — declare a variant:

```css
@import "tailwindcss";
@custom-variant dark (&:is(.dark *));   /* class strategy */
```
Then toggle `class="dark"` on `<html>`. Use `next-themes` for the toggle + no-flash SSR. Theme tokens flip by redefining vars under `.dark`:

```css
:root        { --color-surface: oklch(0.99 0 0); --color-fg: oklch(0.15 0 0); }
.dark        { --color-surface: oklch(0.17 0 0); --color-fg: oklch(0.97 0 0); }
```
Components stay `bg-surface text-fg` — the values swap underneath. For system preference instead of class: `@custom-variant dark (&:where(@media (prefers-color-scheme: dark)))`.

## 4. Responsive & container queries

- **Breakpoints** are mobile-first: unprefixed = all sizes, `sm: md: lg: xl: 2xl:` = min-width and up. Custom: `--breakpoint-3xl: 120rem;` in `@theme`.
- **Container queries are built in** (no plugin): mark a container, query it with `@`:
  ```html
  <div class="@container">
    <div class="grid @md:grid-cols-2 @xl:grid-cols-3">…</div>
  </div>
  ```
  Named containers: `@container/sidebar` → `@md/sidebar:block`. Container queries respond to the **parent's** width — prefer them for reusable components that live in varying layouts.
- **Max-width variants:** `max-lg:` (below lg). Range: `md:max-xl:`.

## 5. Key utilities & syntax

- **Opacity shorthand:** `bg-black/50`, `text-brand/80` (the slash). The old `bg-opacity-*` is gone.
- **Arbitrary values:** `top-[117px]`, `grid-cols-[1fr_2fr]`.
- **Arbitrary CSS variable:** `bg-(--my-var)` — parentheses, **not** `bg-[--my-var]` (v3 syntax, removed).
- **Arbitrary properties:** `[mask-type:luminance]`.
- **Logical & modern:** `size-10` (w+h), `space-y-*`, `gap-*`, `text-pretty`/`text-balance`, `field-sizing-content`, `inset-shadow-*`.
- **`@apply`** still works in component CSS but prefer utilities in markup; if you `@apply` custom utilities defined elsewhere, you may need `@reference "…"` in that CSS module.
- **Custom utilities:** `@utility tab-4 { tab-size: 4; }` (replaces v3 `@layer utilities`).

## 6. v3 → v4 migration (the breaking changes)

| v3 | v4 |
|---|---|
| `tailwind.config.js` + `content` | `@theme` in CSS; auto content detection |
| `@tailwind base; @tailwind components; @tailwind utilities;` | `@import "tailwindcss";` |
| `darkMode: 'class'` | `@custom-variant dark (&:is(.dark *));` |
| `theme.extend.colors` (JS) | `--color-*` in `@theme` |
| `bg-opacity-50` | `bg-black/50` |
| `bg-[--var]` | `bg-(--var)` |
| `outline-none` | `outline-hidden` (true `outline:none` is now `outline-none`) |
| `shadow-sm` / `shadow` | renamed scale: `shadow-xs` / `shadow-sm` (shifted) — re-check sizes |
| `rounded-sm` / `rounded` | `rounded-xs` / `rounded-sm` (shifted) |
| default `border`/`divide` color = gray-200 | now **`currentColor`** — set color explicitly |
| `ring` = 3px blue | `ring` = **1px**, color `currentColor` — use `ring-3` for old width |
| `@layer utilities { … }` | `@utility …` |

Run the official codemod for the bulk: `npx @tailwindcss/upgrade`.

## Gotchas

- **`border` with no color now paints `currentColor`**, not gray — `border` alone inherits text color. Always pair: `border border-gray-200` (or a token).
- **`ring` shrank to 1px** and lost its default blue — borders/focus rings from v3 look different; audit focus styles (`ring-2 ring-ring`).
- **`outline-none` flipped meaning** — for "no visible outline but keep accessibility" use `outline-hidden`; `outline-none` now truly removes it (don't use on focusable elements).
- **Self-referential font var loop:** wiring `next/font` into `--font-sans` inside `@theme` (not `@theme inline`) can create `--font-sans: var(--font-sans)`. Use `@theme inline` or a literal name (see `shadcn.md` Geist bug).
- **No `content` array** means a class only used in a string concatenation the scanner can't see won't generate — keep class names whole/literal in source.
- **Shadow/radius scale shifted** — `shadow`/`rounded` defaults map to different sizes than v3; visually re-check after upgrade.
- `@apply` inside a CSS Module / Vue `<style>` may need `@reference "../globals.css";` so it knows your theme.
