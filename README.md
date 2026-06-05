# frontend-design-new

A **web frontend-design agent skill** for Claude Code and other AI coding agents. It teaches the agent to build modern, beautiful, production-grade websites and web apps — in **any major web framework** — with a strong, opinionated design-quality bar and an anti-AI-slop layer.

> Web only. Not for mobile / React Native.

## Install

Via [skills.sh](https://skills.sh):

```bash
npx skills add ulugbekeshnazarov409/frontend-design-new
```

Or as a Claude Code plugin / manual install: copy this repo into your agent's skills directory (e.g. `~/.claude/skills/frontend-design-new`). The skill is auto-discovered by the root `SKILL.md`.

## What it does

- **Detects your framework first** and matches it — never rewrites a Vue app in React.
- Gives the agent dense, copy-paste-correct, **current-API** references per framework (scaffold → routing → server/client rendering → data → state/reactivity → styling → components → perf/a11y → gotchas).
- Applies a **universal design core** on top: design tokens, Tailwind v4, premium motion, accessibility (WCAG AA), Core Web Vitals, clean TypeScript.
- **Desloppification:** a checklist of ~41 deterministic "AI slop" tells (gradient text, side-stripe cards, purple-gradient palettes, oversized italic-serif heroes…) with fixes, plus a brand-vs-product design register. (Anti-pattern catalog adapted from [impeccable.style](https://impeccable.style).)

## Supported frameworks

Next.js (App Router) · React + Vite (SPA) · Remix / React Router 7 · TanStack Start · Vue 3 + Nuxt · Svelte 5 + SvelteKit · Angular 17+ · Astro · SolidJS + SolidStart · Qwik + Qwik City.

## Structure

```
SKILL.md                       # entry: framework router + universal design philosophy + workflow
references/
  core/                        # framework-agnostic design quality
    tailwind.md  animation.md  architecture.md  slop.md
  frameworks/                  # idiomatic mechanics per framework
    react.md  nextjs.md  react-spa.md  remix.md  tanstack-start.md
    vue-nuxt.md  svelte-kit.md  angular.md  astro.md  solid.md  qwik.md
  components/
    shadcn.md                  # shadcn/ui + ports for other frameworks
```

## License

MIT — see [LICENSE](./LICENSE).
