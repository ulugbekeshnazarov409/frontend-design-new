# shadcn/ui — Production Reference

shadcn/ui is **not a component library** — it's a CLI that copies Radix-based, Tailwind-styled component **source** into your repo. You own the code and edit it. CLI v4 targets Tailwind v4 + React 19. This file: init/add, `cn()`, composition with `asChild`, theming via tokens, forms (RHF+zod), catalog, and the gotchas.

## 1. Init & add

```bash
# scaffold Next + Tailwind v4 + shadcn wired together
npx shadcn@latest init -t next -d        # -d = defaults, NON-interactive (NOT -y)

# into an existing app
npx shadcn@latest init -d

# add primitives (copies source into components/ui/)
npx shadcn@latest add button card dialog form input sonner
```
- `init` creates `components.json` (style, paths, base color, css var mode), wires `globals.css` tokens, adds `lib/utils.ts` with `cn()`.
- `add` writes each component into `components/ui/`. **They are your files** — edit the source to customize; there's no version lock to fight.
- React 19 + npm peer-dep friction: append `--legacy-peer-deps` when prompted (pnpm/bun/yarn usually fine).
- Add a whole block/page: `npx shadcn@latest add login-01`, dashboard blocks, etc.
- Add from a URL / custom registry: `npx shadcn@latest add https://…/r/button.json`.

`components.json` essentials:
```json
{
  "style": "new-york",
  "tailwind": { "css": "app/globals.css", "baseColor": "neutral", "cssVariables": true },
  "aliases": { "components": "@/components", "ui": "@/components/ui", "lib": "@/lib", "utils": "@/lib/utils" }
}
```

## 2. `cn()` — the class merge helper

```ts
// lib/utils.ts (created by init)
import { clsx, type ClassValue } from "clsx"
import { twMerge } from "tailwind-merge"
export function cn(...inputs: ClassValue[]) { return twMerge(clsx(inputs)) }
```
`clsx` handles conditional/array class logic; `twMerge` resolves Tailwind conflicts so the **last** wins (`cn("p-2", "p-4")` → `p-4`). Always pass user `className` through `cn()` so callers can override:
```tsx
<div className={cn("rounded-card border p-4", className)} />
```

## 3. Composition with `asChild` / slots

Radix `asChild` merges a component's behavior onto **your** child element instead of rendering its own — the key to composition without prop explosion.

```tsx
// render a Button as a Next link, keeping button styles + behavior
<Button asChild>
  <Link href="/app">Open app</Link>
</Button>

// trigger a dialog from any element
<DialogTrigger asChild><Button variant="ghost">Edit</Button></DialogTrigger>
```
Build product UI by **composing primitives** (`Card` + `Button` + `Badge`) and passing `children`/slots — not by adding a 20th boolean prop to a mega-component (see `react.md` §6).

Variants use `cva` (class-variance-authority), already in the copied source:
```tsx
const button = cva("inline-flex items-center …", {
  variants: { variant: { default: "...", ghost: "..." }, size: { sm: "...", lg: "..." } },
  defaultVariants: { variant: "default", size: "sm" },
})
```
Add a variant by editing `components/ui/button.tsx` — it's yours.

## 4. Theming

shadcn theming is **tokens** (CSS vars) in `globals.css`, consumed by utilities like `bg-background text-foreground bg-primary`. v4 maps them via `@theme inline`:

```css
:root {
  --background: oklch(1 0 0); --foreground: oklch(0.15 0 0);
  --primary: oklch(0.62 0.19 256); --primary-foreground: oklch(0.98 0 0);
  --radius: 0.625rem;
  /* …card, popover, muted, accent, destructive, border, input, ring… */
}
.dark { --background: oklch(0.17 0 0); --foreground: oklch(0.97 0 0); /* … */ }

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-primary: var(--primary);
  --radius-lg: var(--radius);
  /* maps your design vars → Tailwind utility tokens */
}
```
Recolor the whole UI by editing the `:root`/`.dark` values — every component follows. Generate palettes at ui.shadcn.com themes or tweakcn. Pair with `next-themes` for the toggle. Keep the `--*-foreground` pairing so text contrast holds (see `slop.md` §contrast).

## 5. Forms (React Hook Form + zod)

`add form` brings the `Form*` wrappers around RHF + a zod resolver:
```tsx
const schema = z.object({ email: z.string().email(), name: z.string().min(2) })
type Values = z.infer<typeof schema>

const form = useForm<Values>({ resolver: zodResolver(schema), defaultValues: { email: "", name: "" } })

<Form {...form}>
  <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
    <FormField control={form.control} name="email" render={({ field }) => (
      <FormItem>
        <FormLabel>Email</FormLabel>
        <FormControl><Input {...field} /></FormControl>
        <FormMessage />
      </FormItem>
    )} />
    <Button type="submit">Save</Button>
  </form>
</Form>
```
`FormLabel`/`FormControl`/`FormMessage` auto-wire `id`/`aria-describedby`/`aria-invalid` — accessible by construction (see `architecture.md` §5). The zod schema is the single source of truth — infer the TS type from it (`react.md`/`architecture.md` §6). For Server Actions, validate with the same schema server-side too.

## 6. Component catalog (common)

`button card dialog drawer sheet dropdown-menu popover tooltip command` · `input textarea select checkbox radio-group switch slider form label` · `table data-table tabs accordion collapsible` · `toast`→**`sonner`** (toast is deprecated) · `avatar badge skeleton separator scroll-area` · `calendar date-picker combobox` · `alert alert-dialog` · `navigation-menu menubar breadcrumb pagination` · `carousel resizable chart sidebar`.

Blocks: `dashboard-01`, `sidebar-*`, `login-*`, `products-*` — full composed sections, also copied in and editable.

## Gotchas

- **`-d` not `-y`** for non-interactive init (`-y` isn't the defaults flag in CLI v4).
- **Geist circular font var bug:** init may write `--font-sans: var(--font-sans)` (self-referential) when using `next/font` Geist → fonts silently break. Fix: use literal family names in `@theme inline`, or wire the `next/font` variable name explicitly and reference *that* (see `core/tailwind.md` Gotchas).
- **You own the source** — don't expect `npx shadcn add` to "upgrade" an existing component; it'll prompt to overwrite and you'll lose edits. Re-add intentionally or diff manually.
- **`toast` is deprecated** in favor of `sonner` — add `sonner`, render `<Toaster />` once in the root layout.
- React 19 npm installs: missing `--legacy-peer-deps` causes peer-dep ERESOLVE failures mid-add.
- **`cn()` order matters** — caller `className` must come **last** in the `cn()` call or `twMerge` can't override defaults.
- `asChild` requires a **single** React element child (it clones it); multiple/`{" "}` children break it.
- v4 uses `@theme inline` for the token bridge — copying an older v3-era theme block (HSL + `hsl(var(--x))`) won't match; use the oklch + `@theme inline` shape above.
