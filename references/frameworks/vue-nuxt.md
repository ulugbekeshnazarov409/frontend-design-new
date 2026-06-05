# Vue 3 + Nuxt — Production Reference

Vue 3 (Composition API, `<script setup>`) and **Nuxt** (the full-stack metaframework: SSR, file routing, server routes, auto-imports). Vue 3.4+/3.5 and Nuxt 3.x→4. Use for SSR sites/apps with an approachable, batteries-included DX. Design layer: `core/*`.

> When to choose: you prefer Vue's SFC + reactivity model; Nuxt gives Next-class SSR/SSG/ISR with less ceremony. Plain Vue+Vite SPA = drop Nuxt, keep §1–4.

## 1. Scaffold

```bash
npm create nuxt@latest my-app        # Nuxt (SSR). Plain SPA: npm create vue@latest
cd my-app && npm i
npx nuxi module add tailwindcss      # or @nuxtjs/tailwindcss; Tailwind v4 → core/tailwind.md
```
Nuxt auto-imports components (`components/`), composables (`composables/`), and Vue/Nuxt APIs — no import statements for `ref`, `computed`, `useFetch`, etc.

## 2. Reactivity (Composition API)

```vue
<script setup lang="ts">
const count = ref(0)                          // .value in script, auto-unwrapped in template
const doubled = computed(() => count.value * 2)
const state = reactive({ user: { name: '' } }) // deep reactive object
watchEffect(() => console.log(count.value))    // auto-tracked
watch(count, (n, o) => {})                      // explicit source
</script>
<template>
  <button @click="count++">{{ count }} / {{ doubled }}</button>
</template>
```
- `ref` for primitives (use `.value`), `reactive` for objects; `computed` for derived (don't mirror into a `ref`+watch).
- `defineProps<{ id: string }>()` + `defineEmits<{ save: [id: string] }>()` — typed. `v-model` two-way; `defineModel()` for custom components.
- Lifecycle: `onMounted`, `onUnmounted`. Provide/inject for deep passing. Extract reusable logic into **composables** (`useX()` functions — Vue's hook analog).
- Vue 3.5 reactive props destructure: `const { id } = defineProps<...>()` stays reactive.

## 3. Routing & data (Nuxt)

- **Pages:** files in `pages/` → routes. `[id].vue` param, `[...slug].vue` catch-all. `<NuxtLink>` for nav, `<NuxtPage>`/`<NuxtLayout>` for outlets/layouts.
- **Data fetching (SSR-aware, dedup, no waterfall):**
  ```vue
  <script setup lang="ts">
  const route = useRoute()
  const { data, pending, error, refresh } = await useFetch(`/api/user/${route.params.id}`)
  // useAsyncData(key, () => $fetch(...)) for custom logic
  </script>
  ```
  `useFetch`/`useAsyncData` run on server then hydrate without refetch. Use `$fetch` for client events/mutations.
- **Server routes:** `server/api/user/[id].ts` exporting `defineEventHandler` → `/api/user/:id` (Nitro). Secrets/db live here, never in components. `useRuntimeConfig()` for env.
- SEO: `useHead({...})` / `useSeoMeta({...})`. Rendering modes per route via `routeRules` (SSR/SSG/ISR/SPA).

## 4. State

- Local: `ref`/`reactive`. Cross-component shared: **Pinia** (`npx nuxi module add pinia`) — `defineStore` with state/getters/actions. `useState(key, init)` for SSR-safe shared state in Nuxt.
- Keep server data in `useFetch`/`useAsyncData` cache, not duplicated in Pinia.

## 5. Styling & components

Tailwind v4 (`core/tailwind.md`). Component kits: **shadcn-vue**, **Nuxt UI**, **PrimeVue**, **Radix Vue / Reka UI** (the Vue port of Radix that shadcn-vue builds on). Scoped styles via `<style scoped>`. Tokens/dark/motion: `core/*` (dark mode: `@nuxtjs/color-mode`).

## 6. Performance & a11y

- Auto code-split per page; `<NuxtLink>` prefetches in-viewport links. Lazy components: `<LazyMyComp>` / `defineAsyncComponent`.
- Use `<NuxtImg>`/`@nuxt/image` for optimized images (LCP/CLS). Payload extraction for SSG.
- SSR ⇒ SEO ready; pick `routeRules` per page.
- A11y/CWV/TS: `core/architecture.md`. Use semantic elements; `:focus-visible` rings.

## Gotchas

- **`.value`**: refs need `.value` in `<script>` but are auto-unwrapped in `<template>` — forgetting (or double-using) `.value` is the #1 bug.
- **Lose reactivity** by destructuring a `reactive()` object — use `toRefs()`/`storeToRefs()` (Pinia) to keep it.
- `useFetch` runs **twice conceptually** (server+client) but dedupes via key — give a stable `key`; don't wrap it in lifecycle hooks.
- `server/` code is server-only; importing it into a component bundles/breaks it — call via `$fetch('/api/...')`.
- Nuxt auto-imports mean missing imports "just work" in `app/` but **not** in files outside scanned dirs — add them there.
- Top-level `await` in `<script setup>` makes the component async (needs `<Suspense>`/Nuxt handles pages) — fine in pages, careful in nested components.
