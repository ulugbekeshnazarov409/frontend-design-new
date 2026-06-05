# Desloppification — Killing AI Design Tells

The single biggest quality gap between AI-generated and human-shipped UI isn't bugs — it's **slop**: the reflexive defaults a model reaches for when no one stops it. Purple gradients, side-stripe cards, oversized italic-serif heroes, gradient text, three-stat hero metrics. Individually defensible; together they scream "an AI made this." This file is the checklist to scan output against **before shipping**.

> Catalog adapted from **impeccable.style** (the `/slop` rule set, ~41 deterministic tells). Use it as design judgement, not a literal linter.

## How to use this file

1. **Match the existing system first.** If the repo has design tokens, components, fonts, spacing — use them. Slop fixes never mean inventing a *new* look; they mean removing the AI-default one. Don't overwrite a deliberate design system to satisfy a rule.
2. **Scan by group** after a build (typography → color → layout → motion → copy → imagery → general). Each tell below is `Tell → Why it reads as AI → Fix`.
3. **Most tells are about restraint.** The fix is usually *remove one thing*, not add.

## Two registers: Brand lane vs Product lane

Same rules, different tolerances. Decide which lane you're in before applying.

| | **Brand lane** | **Product lane** |
|---|---|---|
| Surface | landing, campaign, editorial, marketing | app UI, admin, dashboard, settings |
| Goal | impression — *the look is the product* | task completion — design serves the work |
| Type | distinctive display face, real personality | one fluent, legible family; tight hierarchy |
| Color | committed palette, can be bold | restrained semantic palette (success/warn/error) |
| Hero | image-led, large, opinionated | no hero; density + scannability |
| Spacing | generous, dramatic rhythm | compact, consistent, repeatable |
| Components | bespoke, one-off allowed | repeatable primitives, predictable states |

A bold image-led hero is right in brand, wrong in a settings page. A dense data table is right in product, lifeless on a landing page. When unsure which lane, ask.

---

## Visual details (7)

1. **Accent border on a rounded card.** Thick colored border wrapping a rounded card. *Reads AI:* border fights the radius, looks bolted on. *Fix:* drop the border or the radius — pick one edge treatment.
2. **Glassmorphism everywhere.** Blur/frosted-glass surfaces used as decoration. *Reads AI:* effect without a layering problem to solve. *Fix:* reserve blur for genuine overlay/depth (sticky nav over content); otherwise solid surfaces.
3. **Side-tab accent border.** Thick colored stripe on **one** side of a card. *Reads AI:* the most recognizable generated-UI tell. *Fix:* remove it; if you need status, use a small dot, icon, or text color.
4. **Ghost card (hairline + wide shadow).** 1px hairline border paired with a wide diffuse shadow. *Reads AI:* recurring generated signature — two elevation cues at once. *Fix:* commit to one — a defined edge **or** soft elevation, never both.
5. **Repeating-gradient stripes.** `repeating-linear-gradient` stripe texture on surfaces. *Reads AI:* filler decoration. *Fix:* deliberate texture (subtle noise, real pattern) or leave the surface plain.
6. **Extreme border-radius.** 24px+ radius on small cards/sections. *Reads AI:* everything melts into the same soft blob. *Fix:* cards 12–16px; reserve full-pill (`9999px`) for tags, chips, buttons.
7. **Hand-drawn SVG illustration.** Hand-coded SVG scenes/mascots. *Reads AI:* amateur doodle, not whimsy. *Fix:* real assets, a proper illustration set, or ship none.

## Typography (10)

8. **Flat type hierarchy.** Heading and body sizes too close. *Reads AI:* no visual rank, nothing leads. *Fix:* fewer steps, larger jumps — ≥1.25 ratio between levels.
9. **Icon tile above heading.** Small rounded-square icon stacked over a heading in a feature card. *Reads AI:* the universal AI feature-card template. *Fix:* icon beside the heading, or no container around it.
10. **Italic serif display hero.** Oversized italic serif as the primary headline. *Reads AI:* the AI-startup landing tell. *Fix:* set it roman, or use a non-serif display face with personality.
11. **Eyebrow / pill chip over headline.** Tiny uppercase letter-spaced label above the headline. *Reads AI:* default SaaS hero scaffolding. *Fix:* drop it or fold it into the headline; a breadcrumb is fine if real.
12. **Repeated section kickers.** Tiny uppercase tracked labels above every section. *Reads AI:* "editorial scaffolding" applied mechanically. *Fix:* let structure/spacing separate sections; use a kicker only where it's genuinely a category.
13. **Oversized hero headline.** A full sentence set at display size. *Reads AI:* eats the viewport, nothing above the fold. *Fix:* punchy 1–4 words at display size; move the sentence to a subhead.
14. **Crushed letter-spacing.** Negative tracking so tight glyphs touch. *Reads AI:* destroys legibility for "designy" effect. *Fix:* tighten display optically (≈ -0.01 to -0.03em), never on body.
15. **Overused font.** Inter, Geist, Space Grotesk, Instrument Serif. *Reads AI:* every AI UI converges on the same handful. *Fix:* choose a distinctive face with character (still legible). Acceptable as a *body* default; avoid as the *brand* voice.
16. **Single font for everything.** One family, one weight feel. *Reads AI:* no contrast, no hierarchy. *Fix:* pair a display face with a refined body face — or at least exploit weight/size/tracking contrast.
17. **All-caps body text.** Long passages in uppercase. *Reads AI:* we read by word-shape, which caps erase. *Fix:* sentence case for anything longer than a label.

## Color & contrast (5)

18. **AI palette.** Purple/violet gradients, cyan-on-dark. *Reads AI:* the single most recognizable color tell. *Fix:* pick an intentional palette anchored to brand; if you must use violet, make it deliberate, not a gradient.
19. **Dark mode with glowing accents.** Dark bg + colored `box-shadow` glows. *Reads AI:* the default "cool" AI look. *Fix:* purposeful subtle lighting; elevation via real surfaces, not neon glow.
20. **Gradient text.** Gradient fill on text. *Reads AI:* decoration over meaning, kills scannability. *Fix:* solid color. Reserve gradient for large display brand moments only, never body or UI text.
21. **Gray text on colored background.** Mid-gray copy on a colored surface. *Reads AI:* washed-out, low contrast. *Fix:* tint of the background (much darker/lighter) or near-white/near-black; verify contrast.
22. **Reflexive cream / beige.** Warm off-white page background as the "tasteful" default. *Reads AI:* the safe choice everyone defaults to. *Fix:* choose a deliberate neutral that fits the brand, not automatic beige.

## Layout & space (8)

23. **Hero metric row.** Big number / small label × 3, gradient accent. *Reads AI:* used everywhere, trusted nowhere. *Fix:* show metrics only with real, meaningful numbers and a clear source; otherwise cut.
24. **Identical card grids.** Same-size cards, icon+heading+text, repeated. *Reads AI:* the default AI homepage. *Fix:* vary emphasis — feature one card, mix sizes/layouts, break the grid intentionally.
25. **Monotonous spacing.** One spacing value everywhere. *Reads AI:* no rhythm. *Fix:* tight gaps for related items, generous gaps between sections — a spacing scale, not a constant.
26. **Nested cards.** Cards inside cards inside cards. *Reads AI:* visual noise, fake depth. *Fix:* flatten — separate with spacing, dividers, and type weight instead of more boxes.
27. **Numbered markers (01 / 02 / 03).** Big numbered labels on non-sequential sections. *Reads AI:* editorial scaffold, one tier deeper. *Fix:* use numbers only when the section *is* an ordered sequence (steps, ranking).
28. **Line length too long.** Text wider than ~80 characters. *Reads AI:* the eye loses the next line. *Fix:* `max-width: 65ch–75ch` on text containers.
29. **Content overflow.** Content wider than its container. *Reads AI:* spills or forces a horizontal scrollbar. *Fix:* let text wrap, constrain widths, `min-w-0` on flex children, or add an intentional scroll affordance.
30. **Clipped positioned child.** Absolutely-positioned popover/tooltip cut by an `overflow:hidden` ancestor. *Reads AI:* menus and tooltips chopped off. *Fix:* allow overflow, or portal the layer out of the clipping container.

## Motion (3)

31. **Bounce / elastic easing.** Springy overshoot on dialogs/cards. *Reads AI:* dated and tacky on UI chrome. *Fix:* smooth `ease-out` (quart/quint/expo). Reserve spring physics for things that read as physical (drag, pull-to-refresh).
32. **Layout-property animation.** Animating `width`/`height`/`padding`/`margin`/`top`/`left`. *Reads AI:* layout thrash, janky. *Fix:* animate `transform`/`opacity` only; for height use `grid-template-rows: 0fr → 1fr` or `interpolate-size`.
33. **Image hover transform.** Scale/rotate an image on hover. *Reads AI:* recurring generated signature. *Fix:* let imagery sit still, or use a subtle purposeful interaction (slight overlay, caption reveal).

## Copy (4)

34. **Em-dash overuse.** Multiple em-dashes per paragraph. *Reads AI:* the cadence tell. *Fix:* commas, colons, periods, parentheses.
35. **Marketing buzzwords.** *streamline, empower, supercharge, world-class, enterprise-grade, seamless.* *Reads AI:* instant tell. *Fix:* a specific verb + noun for what the product literally does.
36. **Aphoristic cadence.** Sections ending on a short manufactured-contrast rebuttal ("It's not X. It's Y."). *Reads AI:* AI rhythm, not a voice. *Fix:* vary sentence shape; cut the punchy-rebuttal ending.
37. **"Theater" framing.** Dismissing things as "X theater" / "just theater." *Reads AI:* a recurring generated tic. *Fix:* say plainly what the thing does or doesn't do.

## Imagery (1)

38. **Broken / placeholder image.** `<img>` with empty, missing, or `placeholder.png` src. *Reads AI:* ships as a broken-image box. *Fix:* real images, generated assets, or remove the tag.

## General quality (the rest → ~41)

39. **Cramped padding.** Text near the container edge. *Fix:* ≥8px (12–16px ideal) interior padding.
40. **Body text touching viewport edge.** Paragraphs flush to the screen edge. *Fix:* wrap in a container with ≥16px padding, or `max-width` + `mx-auto`.
41. **Justified text without hyphenation.** Creates rivers of whitespace. *Fix:* `text-align:left`, or `hyphens:auto` if you must justify.

Plus these always-on quality checks (from the same rule set):

- **Skipped heading level** (h1→h3) — breaks screen-reader nav. Keep levels sequential; one `<h1>` per page.
- **Tight line-height** (<1.3 on body) — set body `1.5–1.7`.
- **Tiny body text** (<12px) — 14px minimum, 16px ideal.
- **Wide body letter-spacing** (>0.05em) — reserve tracking for short labels/caps.
- **Low contrast text** — meet WCAG AA: 4.5:1 body, 3:1 large/UI.

---

## Pre-ship audit (score each 0–4, fix anything ≤2)

| Dimension | What to check |
|---|---|
| **Accessibility** | semantic HTML, heading order, every input named, focus-visible ring (3:1), keyboard reachable, WCAG AA contrast |
| **Performance** | LCP image optimized/priority, no layout-property animation, minimal client JS, no CLS from late assets |
| **Theming** | colors/spacing/radius/type from tokens — no raw hex/px; dark mode resolves via tokens |
| **Responsive** | works 360px → wide; line-length capped; no horizontal scroll; touch targets ≥44px |
| **Anti-patterns** | run the 41 tells above; zero side-stripe cards, gradient text, AI-purple, oversized italic-serif hero |

If you changed an existing codebase: confirm you **reused its tokens/components** and didn't introduce a second, parallel design language.
