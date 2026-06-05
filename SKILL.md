---
name: frontend-design-new
description: Master system for building modern, beautiful, production-grade WEB frontends in ANY major framework — Next.js, React (Vite SPA), Remix / React Router 7, TanStack Start, Vue 3 + Nuxt, Svelte 5 + SvelteKit, Angular, Astro, SolidJS + SolidStart, and Qwik — with Tailwind CSS v4, design tokens, premium motion, accessibility, performance, and an anti-AI-slop design layer. Use for ANY task that scaffolds, structures, styles, animates, or refactors a web app or website in any of these frameworks — project architecture, routing, server vs client rendering, data fetching, mutations/actions, state & reactivity (hooks/signals/runes), Tailwind v4 CSS-first @theme tokens & dark mode, component libraries (shadcn/ui + ports), premium animation (easing tokens, @starting-style, native scroll-driven animations, View Transitions, @property), Core Web Vitals (LCP/INP/CLS), accessibility (WCAG AA), clean TypeScript, and desloppification (removing generic AI design tells, brand vs product register). Triggers — next.js, react, vite, remix, react router, tanstack start/router, vue, nuxt, svelte, sveltekit, runes, angular, signals, astro, islands, solid, solidstart, qwik, tailwind v4, @theme, shadcn, design tokens, dark mode, scroll animation, view transition, core web vitals, accessibility, AI slop, "build a website/landing page/dashboard/app in <framework>", "make it beautiful/fast/animated", "design a great site". WEB ONLY — not mobile/React Native.
---

# Frontend Design — Any Web Framework + Tailwind v4 + Design Quality

Build websites and web apps that look intentional and premium (Linear / Vercel / Stripe tier), are architected to scale, fast by default, accessible, and animated with taste — **in whatever framework the project uses**. This skill is the playbook: a universal design-quality core plus a per-framework reference for the mechanics. Opinionated defaults, current APIs, copy-paste-correct code.

> **Web only.** This skill is for building web frontends (not mobile / React Native). The design layer (`core/*`) is framework-agnostic; the `frameworks/*` files give the idiomatic mechanics for each.
> **Versions current as of mid-2026 — verify at build time.** Next 15/16, React 19 (Compiler stable), Vue 3.5 / Nuxt 3–4, Svelte 5 (runes), Angular 17+ (standalone/signals), Astro 5, Solid 1.9 / SolidStart, Qwik, Tailwind v4 (CSS-first), TypeScript strict.

## Step 0 — Detect the framework FIRST

Before anything, determine the framework: check `package.json` deps and config files (`next.config`, `nuxt.config`, `svelte.config`, `angular.json`, `astro.config`, `vite.config`, `app.config` for TanStack/Solid). Match what's there — **never** rewrite a Vue app in React. If it's a green-field "build me a site" with no framework named, pick using the router table below and say which you chose and why.

## Pick your framework → reference

| Framework | Choose it when | Reference |
|---|---|---|
| **Next.js** (App Router) | full-stack React app, RSC/streaming, biggest ecosystem, Vercel | `references/frameworks/nextjs.md` |
| **React + Vite (SPA)** | app behind auth, SEO irrelevant, minimal infra | `references/frameworks/react-spa.md` |
| **Remix / React Router 7** | web-platform forms model, nested routes, any runtime | `references/frameworks/remix.md` |
| **TanStack Start** | end-to-end type-safe routing + server fns, Vite DX | `references/frameworks/tanstack-start.md` |
| **Vue 3 + Nuxt** | Vue SFC + reactivity, batteries-included SSR | `references/frameworks/vue-nuxt.md` |
| **Svelte 5 + SvelteKit** | smallest bundles, compiler model, lean DX | `references/frameworks/svelte-kit.md` |
| **Angular 17+** | large/enterprise app, opinionated typed framework | `references/frameworks/angular.md` |
| **Astro** | content/marketing/blog/docs — zero-JS, best SEO | `references/frameworks/astro.md` |
| **SolidJS + SolidStart** | React-like JSX + fine-grained perf | `references/frameworks/solid.md` |
| **Qwik + Qwik City** | huge site, instant startup (resumability) | `references/frameworks/qwik.md` |
| **React language** (hooks, React 19, Compiler) — shared by Next/Remix/TanStack/Vite | `references/frameworks/react.md` |

The **design core below applies to every one of them.**

## The philosophy (what separates pro from generic-AI output) — universal

1. **Tokens first, always.** Color, spacing, type, radius, easing live as design tokens (CSS variables, ideally in Tailwind `@theme`). Components reference tokens, never raw hex/px. This is what makes theming, dark mode, and consistency possible. → `references/core/tailwind.md`
2. **Render on the server, hydrate the minimum.** Every framework here has an SSR/zero-JS story (RSC, islands, resumability, loaders). Ship the least client JS — it's the single biggest INP/LCP lever. The per-framework file shows how.
3. **Architecture that scales, one-directional imports.** Routing layer stays thin; real code lives in feature modules with a shared tier; dependencies flow one way; modules don't import sideways. → `references/core/architecture.md`
4. **Compose, don't configure.** Build UI by composing small primitives (slots/`children`/`asChild`) instead of prop-exploding mega-components. → `references/components/shadcn.md`
5. **Motion on the compositor, with restraint.** Animate only `transform`/`opacity`/`filter`. Use the timing table. Honor `prefers-reduced-motion`. Native scroll-driven CSS + View Transitions replace most JS animation. → `references/core/animation.md`
6. **Accessibility is non-negotiable.** Semantic HTML first ("no ARIA beats bad ARIA"), WCAG AA contrast, keyboard + focus management, native `<dialog>` over hand-rolled modals. → `references/core/architecture.md`
7. **TypeScript makes illegal states unrepresentable.** `strict`, no `any`, discriminated unions for variants, `satisfies`, derive types from data.
8. **Desloppify — hunt the AI tells.** Generic AI output has a signature: purple gradients, side-stripe cards, gradient text, oversized italic-serif heroes, three-stat hero metrics. Scan for and strip them before shipping; match the existing design system instead of inventing a new one. Decide the register first — **brand lane** (impression-led) vs **product lane** (task-led). → `references/core/slop.md`

## The golden workflow (any framework)

0. **Detect framework + pick register.** (Step 0 above.) Brand lane (landing/editorial) vs product lane (app/dashboard). → `references/core/slop.md`
1. **Scaffold** with the framework's own CLI (each `frameworks/*.md` gives the exact command), then add Tailwind v4. → framework file + `references/core/tailwind.md`
2. **Architecture** → lay out the routing layer + feature modules + shared tier per the framework's idiom. → `references/core/architecture.md` + framework file
3. **Tokens & theme** → define `@theme` design tokens + dark mode + easing tokens in your global CSS. → `references/core/tailwind.md` + `references/core/animation.md`
4. **Components** → install/compose a component kit (shadcn/ui or its port for your framework). → `references/components/shadcn.md`
5. **Build screens** → render data on the server, keep interactivity at small client leaves/islands. → framework file
6. **Animate** → entrance (`@starting-style`), reveals (scroll-driven `view()`), micro-interactions (transform/opacity), page morphs (View Transitions). → `references/core/animation.md`
7. **Polish** → slop pass (the ~41 anti-pattern checklist), Core Web Vitals pass, a11y pass, TS strict pass. → `references/core/slop.md` + `references/core/architecture.md`

## Decision guide — the design core (framework-agnostic)

| Task | Reference |
|---|---|
| Tailwind v4 install, `@theme` tokens, dark mode, responsive + container queries, utilities, v3→v4 migration | `references/core/tailwind.md` |
| Easing tokens, spring-as-`linear()`, timing table, micro-interactions, `@starting-style`, scroll-driven `view()`/`scroll()`, View Transitions, `@property`, reduced motion | `references/core/animation.md` |
| Folder structure, unidirectional imports, clean code, Core Web Vitals (LCP/INP/CLS), accessibility (WCAG/focus/ARIA), TypeScript discipline | `references/core/architecture.md` |
| Avoiding AI slop / design tells, brand-vs-product register, the ~41 anti-patterns (type/color/motion/layout/copy), pre-ship design audit | `references/core/slop.md` |
| Component kits: shadcn/ui init/add, `cn()`, `asChild` composition, theming, forms; ports for Vue/Svelte/Solid/Angular/Qwik | `references/components/shadcn.md` |

For framework mechanics (routing, data, state), use the **Pick your framework** table above.

## Quick-start (Next.js example — see each framework file for its own)

```bash
# Next + Tailwind v4 + shadcn wired together
npx shadcn@latest init -t next -d
npx shadcn@latest add button card dialog form input sonner
# React 19 peer-dep friction on npm: add --legacy-peer-deps when prompted
```

```css
/* global CSS — tokens + dark mode + motion tokens (works in every framework) */
@import "tailwindcss";
@custom-variant dark (&:is(.dark *));

@theme {
  --color-brand: oklch(0.62 0.19 256);
  --radius-card: 1rem;
  --ease-snappy: cubic-bezier(0.16, 1, 0.3, 1);        /* premium decel */
  --ease-overshoot: cubic-bezier(0.34, 1.56, 0.64, 1); /* bounce — sparingly */
}
```

```css
/* Entrance animation, zero JS, no flash — framework-agnostic */
.card {
  opacity: 1; transform: translateY(0);
  transition: opacity .3s var(--ease-snappy), transform .3s var(--ease-snappy);
}
@starting-style { .card { opacity: 0; transform: translateY(12px); } }
```

## Top gotchas (cross-framework)

- **Match the existing framework & system** — detect first (Step 0); don't introduce a second framework or a parallel design language into a repo that already has one.
- **Tailwind v4:** no `tailwind.config.js` by default — tokens go in `@theme` in CSS. `border` default color is now `currentColor` (set it explicitly). `outline-none` → `outline-hidden`. `bg-opacity-*` → `bg-black/50`. CSS-var class is `bg-(--x)` not `bg-[--x]`. → `references/core/tailwind.md`
- **Server vs client boundary** exists in every framework (RSC `"use client"`, islands `client:*`, runes `$effect`, Qwik `$`, Solid run-once) — keep server-only code (db/secrets) out of client modules. See the framework file.
- **Reactivity reads differ:** React hooks vs Vue `.value`/`reactive` vs Svelte runes (`$state`/`$derived`) vs Angular/Solid/Qwik signals (`count()` / `.value`) — don't port one framework's pattern into another. Derive with computed/memo/`$derived`, not effects.
- **Animation:** never transition `width/height/top/left/margin` for motion (layout thrash) — use `transform`. Gate non-essential motion behind `prefers-reduced-motion`. → `references/core/animation.md`
- **A11y:** every input needs an accessible name; one `<h1>`, no skipped heading levels; restore focus to trigger on modal close; `:focus-visible` ring meeting 3:1 contrast. → `references/core/architecture.md`
- **Slop tells (instant AI giveaways — never ship):** purple/violet gradient or cyan-on-dark palette, thick accent border on one side of a card, gradient-filled text, oversized italic-serif hero, three-stat hero-metric row, glassmorphism everywhere, em-dash-heavy buzzword copy. Full checklist + fixes in `references/core/slop.md`.

## How to use the references

Each file is self-contained, dense, copy-paste-correct, with the current API surface. Flow: **detect the framework → load its `frameworks/*.md` + the `core/*` design files the task needs**. For a full build, walk the golden workflow, pulling the framework file for mechanics and `core/*` for the design quality bar. Default to the opinionated choices here unless the user overrides — the goal is maximal quality with minimal friction.
