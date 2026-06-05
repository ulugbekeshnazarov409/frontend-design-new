# Svelte 5 + SvelteKit — Production Reference

Svelte 5 (the **runes** reactivity model) + **SvelteKit** (routing, load functions, form actions, SSR/SSG). Compiles to small, fast vanilla JS — minimal runtime. Use for lean, fast sites/apps with excellent DX. Design layer: `core/*`.

> Svelte 5 replaced the `$:`/`export let` model with **runes** (`$state`, `$derived`, `$effect`, `$props`). Code below is Svelte 5. When to choose: smallest bundles, love the compiler model. SSR/SEO via SvelteKit.

## 1. Scaffold

```bash
npx sv create my-app          # SvelteKit (choose TS, ESLint). Older: npm create svelte@latest
cd my-app && npm i
npx sv add tailwindcss        # Tailwind v4 (core/tailwind.md)
```

## 2. Reactivity — runes (Svelte 5)

```svelte
<script lang="ts">
  let { id, onSave }: { id: string; onSave?: (id: string) => void } = $props()  // props
  let count = $state(0)                       // reactive state
  let doubled = $derived(count * 2)           // derived (recomputes automatically)
  $effect(() => { console.log(count) })       // side effect on dep change (client)
</script>
<button onclick={() => count++}>{count} / {doubled}</button>
```
- `$state` = reactive (deep for objects/arrays via proxy); `$derived(expr)` or `$derived.by(() => …)` for computed — **don't** recompute in an effect.
- `$props()` destructures props (replaces `export let`); `$bindable()` for two-way. `$effect` runs after DOM update, client-only, returns cleanup.
- Events are plain attributes now: `onclick` (not `on:click`); snippets (`{#snippet}`/`{@render}`) replace slots.
- Share logic via `.svelte.ts` modules exporting rune-based state (runes work outside components in `.svelte.js/ts`).

## 3. Routing & data (SvelteKit)

- **Routes** = folders in `src/routes/`: `+page.svelte` (UI), `+layout.svelte` (shell with `{@render children()}`), `[id]/` param, `[...rest]/` catch-all.
- **Load data** (runs on server for SSR, then client on nav):
  ```ts
  // src/routes/users/[id]/+page.ts   (universal)  OR  +page.server.ts (server-only: db/secrets)
  import type { PageLoad } from './$types'
  export const load: PageLoad = async ({ params, fetch }) => {
    const user = await (await fetch(`/api/users/${params.id}`)).json()
    return { user }
  }
  ```
  Access in page: `let { data }: { data: PageData } = $props()`. Use `+page.server.ts` when you need the DB/secrets.
- **Form actions** (mutations, work without JS):
  ```ts
  // +page.server.ts
  export const actions = {
    save: async ({ request, params }) => { const fd = await request.formData(); /* update */ return { ok: true } }
  }
  ```
  ```svelte
  <form method="POST" action="?/save" use:enhance> … </form>   <!-- use:enhance = progressive AJAX -->
  ```
- **API routes:** `+server.ts` exporting `GET`/`POST`. SEO/meta in `<svelte:head>`. Prerender: `export const prerender = true`.

## 4. State

Local: `$state`. Shared: export rune state from a `.svelte.ts` module (idiomatic Svelte 5) or use stores (`writable`/`readable` still supported). SvelteKit's `load` is the server-data source — don't duplicate into stores. Context API (`setContext`/`getContext`) for tree-scoped state.

## 5. Styling & components

`<style>` in a component is **scoped by default**. Tailwind v4 via `npx sv add tailwindcss` (`core/tailwind.md`). Component kits: **shadcn-svelte**, **Bits UI** / **Melt UI** (headless), **Skeleton**. Tokens/dark/motion: `core/*` (dark mode via `mode-watcher`).

## 6. Performance & a11y

- Tiny output — no virtual DOM; great INP/bundle baseline. Per-route code splitting; `data-sveltekit-preload-data` prefetch on hover.
- `enhanced:img`/`@sveltejs/enhanced-img` for images. `prerender` content pages for SSG SEO.
- **Svelte warns on a11y at compile time** (missing alt, label, roles) — fix the warnings, don't suppress.
- CWV/TS: `core/architecture.md`.

## Gotchas

- **Don't compute derived state in `$effect`** — use `$derived`. Effects are for side effects (DOM, subscriptions), and writing state in them can loop.
- Runes only work in `.svelte` and `.svelte.ts/js` files — plain `.ts` won't get reactivity.
- `$state` objects are **proxies** — reassigning whole arrays/objects works; deep mutation is tracked, but spreading into a non-rune var loses reactivity.
- `+page.ts` (universal) runs on server **and** client; `+page.server.ts` is server-only — put secrets/db only in `.server.`.
- Migrating Svelte 4 habits (`export let`, `$:`, `on:click`, slots) into Svelte 5 mixes models — commit to runes + snippets.
- `use:enhance` is what makes form actions feel SPA-fast; without it forms still work but full-reload.
