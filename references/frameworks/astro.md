# Astro — Production Reference

Astro is a **content-first, MPA, islands-architecture** framework: ships **zero JS by default**, server-renders HTML, and hydrates only the interactive "islands" you opt in. The best choice for **marketing sites, blogs, docs, landing pages, portfolios** — anything content-heavy where speed + SEO matter most. Astro 5 (Content Layer, Server Islands). Design layer: `core/*`.

> When to choose: content/marketing/blog/docs where most of the page is static. For app-heavy/interactive products, prefer Next/Nuxt/SvelteKit. Astro can embed React/Vue/Svelte/Solid components as islands — you don't have to pick one UI lib.

## 1. Scaffold

```bash
npm create astro@latest my-site
cd my-site
npx astro add tailwind          # Tailwind v4 via @tailwindcss/vite (core/tailwind.md)
npx astro add react             # optional: add any UI framework for islands (react|vue|svelte|solid)
```
Output modes: `static` (SSG, default), `server` (SSR), or `hybrid`/per-route. Add an adapter (`@astrojs/vercel`, `node`, `cloudflare`) for SSR/server islands.

## 2. `.astro` components

```astro
---
// component script — runs at BUILD (or request in SSR), server-only. TS here.
const { title } = Astro.props
const posts = await getPosts()
---
<section>
  <h1>{title}</h1>
  {posts.map((p) => <article>{p.title}</article>)}
  <slot />            <!-- children -->
</section>
<style>section { padding: 2rem; }</style>  <!-- scoped by default -->
```
- Frontmatter (`---`) is server code; the template is HTML-with-JSX-expressions. No client JS is shipped unless you add an island.
- Layouts: `.astro` files in `src/layouts/` wrapping `<slot />`. Components compose freely.

## 3. Routing & content

- **File routing:** `src/pages/*.astro|.md|.mdx` → routes. `[id].astro` param, `[...slug].astro` catch-all, `getStaticPaths()` for SSG dynamic pages.
- **Content Layer (Astro 5):** define collections in `src/content.config.ts` with a **zod schema** (typed frontmatter), load Markdown/MDX/remote data:
  ```ts
  import { defineCollection, z } from 'astro:content'
  const blog = defineCollection({ schema: z.object({ title: z.string(), date: z.date() }) })
  export const collections = { blog }
  ```
  Query with `getCollection('blog')` / `getEntry`. Renders MD/MDX to HTML at build.
- **Endpoints:** `src/pages/api/x.ts` exporting `GET`/`POST`. SEO: native `<head>`, plus `@astrojs/sitemap`, canonical, OG tags — Astro's SEO is excellent.

## 4. Islands & interactivity

Add interactivity only where needed, with a hydration directive:
```astro
<Counter client:load />     <!-- hydrate immediately -->
<Chart client:visible />    <!-- hydrate when scrolled into view (best default) -->
<Search client:idle />      <!-- hydrate on idle -->
<Widget client:only="react" /> <!-- skip SSR, client-only -->
```
- **Server Islands (Astro 5):** `<Cart server:defer>` renders the page statically and streams personalized/dynamic bits per request — static speed + dynamic content.
- Islands are isolated; share state across them with **nanostores** (`@nanostores/*`), not framework context.

## 5. Styling

`<style>` scoped per component; Tailwind v4 (`npx astro add tailwind`, `core/tailwind.md`). For interactive islands you can use shadcn/ui (React island), shadcn-svelte, etc. Tokens/dark/motion: `core/*`. Astro's **View Transitions** (`<ClientRouter />`) give SPA-like page morphs with MPA simplicity (see `core/animation.md` §6).

## 6. Performance & a11y

- **Zero-JS baseline** → near-perfect Lighthouse for content; only islands cost JS. This is the framework's whole point — keep islands few and `client:visible`.
- Use `<Image />`/`<Picture />` from `astro:assets` for optimized, sized images (LCP/CLS).
- SSG → instant TTFB on a CDN; SSR/server-islands for dynamic.
- CWV/a11y/TS: `core/architecture.md`. Semantic HTML by default since you're writing close to HTML.

## Gotchas

- **`.astro` components don't re-render** — they're not reactive. Anything dynamic on the client must be an island (React/Vue/Svelte/Solid) or a `<script>`.
- Frontmatter runs at **build time** for static output — request-time data needs `output: 'server'`/SSR or a server island.
- Picking `client:load` everywhere defeats Astro — default to `client:visible`/`client:idle`; ship the least JS.
- Sharing state between islands via framework context **doesn't work** (separate roots) — use nanostores.
- `client:only` skips SSR (no SSR HTML, possible layout shift) — only for truly browser-only widgets.
- Don't build a heavily interactive app SPA-style in Astro — that's fighting the MPA model; reach for Next/Nuxt/SvelteKit.
