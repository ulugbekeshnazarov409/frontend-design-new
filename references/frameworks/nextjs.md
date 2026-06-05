# Next.js App Router — Production Reference (Next 15/16, React 19)

Code is **Next.js 15-accurate**. APIs that changed in Next 16 are flagged **[Next 16]**. Unchanged across 15/16: async `params`/`searchParams`/`cookies()`/`headers()`, fetch-uncached-by-default, dynamic GET handlers, `"use client"`/`"use server"`, Metadata API, image/font/link.

## 1. File conventions (`app/`)

| File | Purpose |
|---|---|
| `layout.tsx` | Shared UI; **preserves state**, doesn't re-render on nav. Root layout required, renders `<html>`/`<body>`. |
| `page.tsx` | Public route UI. Segment routable only with `page` or `route`. |
| `loading.tsx` | Instant loading UI; auto-wraps segment in `<Suspense>`. |
| `error.tsx` | Segment error boundary — **must be `"use client"`**; gets `error`, `reset`. |
| `global-error.tsx` | Root boundary; renders own `<html>`/`<body>`. |
| `not-found.tsx` | UI for `notFound()` / unmatched. |
| `route.ts` | API endpoint (Route Handler). Can't coexist with `page.tsx` in same segment. |
| `template.tsx` | Like layout but **new instance each nav** (state not preserved, effects re-run). Use for enter animations / per-nav resets. |
| `default.tsx` | Fallback for unmatched parallel-route slots. |

Render hierarchy per segment: `layout → template → error → loading → not-found → page`, recursive.

### Folder conventions

| Syntax | Meaning |
|---|---|
| `[slug]` / `[...slug]` / `[[...slug]]` | dynamic / catch-all / optional catch-all |
| `(group)` | **route group** — organizational, omitted from URL; enables multiple root layouts & scoped layouts/loading |
| `_folder` | **private** — opts folder + children out of routing (colocation) |
| `@folder` | named slot (parallel route) |
| `(.)` `(..)` `(...)` | intercept same / up-one / from-root |

Colocation is safe: only `page`/`route` is served, so components/utils inside route folders aren't routable.

## 2. Layouts & pages

```tsx
// app/layout.tsx (required root)
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return <html lang="en"><body>{children}</body></html>
}
```

```tsx
// app/blog/[slug]/page.tsx — params is a Promise (Next 15+)
export default async function Page({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params
  const post = await getPost(slug)
  return <h1>{post.title}</h1>
}
```

`searchParams` opts the page into **dynamic rendering**:
```tsx
export default async function Page({ searchParams }: {
  searchParams: Promise<{ [k: string]: string | string[] | undefined }>
}) {
  const { q } = await searchParams
}
```
Use `searchParams` prop to **load** data; `useSearchParams()` (client) to filter already-loaded data.

SSG for dynamic segments:
```tsx
export async function generateStaticParams() {
  return (await getPosts()).map((p) => ({ slug: p.slug }))
}
export const dynamicParams = false  // 404 for params not pre-generated
```

## 3. Server vs Client Components

Default = **Server Component** unless the file (or an importing ancestor) has `"use client"`.

| Client Component for | Server Component for |
|---|---|
| state, `onClick`/`onChange`, `useEffect`, hooks | data fetching close to source |
| browser APIs (`window`, `localStorage`) | secrets / API keys (never shipped) |
| context providers, client-only libs | smaller client bundle, faster FCP/streaming |

**`"use client"` is a boundary:** every module imported by a `"use client"` file joins the client bundle. It does NOT apply to Server Components passed as `children`/props. Push the directive to leaves:

```tsx
// app/layout.tsx stays a Server Component
import Search from './search'   // "use client"
import Logo from './logo'       // Server Component
export default function Layout({ children }) {
  return <><nav><Logo /><Search /></nav><main>{children}</main></>
}
```

Pass serializable data server→client; interleave Server inside Client via `children`:
```tsx
// Modal is "use client"; Cart renders on server, passed as child
<Modal><Cart /></Modal>
```

Render context providers **deep** (wrap `{children}`, not `<html>`). Keep secrets server-only:
```ts
import 'server-only'   // build error if imported into a client module
export async function getData() {
  return fetch('https://api', { headers: { authorization: process.env.API_KEY! } }).then(r => r.json())
}
```
Only `NEXT_PUBLIC_`-prefixed env vars reach the client.

## 4. Data fetching

```tsx
// async Server Component
export default async function Page() {
  const posts = await fetch('https://api/blog').then(r => r.json())  // or ORM: await db.select()...
  return <ul>{posts.map(p => <li key={p.id}>{p.title}</li>)}</ul>
}
```

- **Request memoization:** identical `fetch` calls in one render are deduped — fetch where needed, don't prop-drill.
- Dedup non-`fetch` (ORM) work with `React.cache`:
  ```ts
  import { cache } from 'react'
  export const getUser = cache(async (id) => db.user.findUnique({ where: { id } }))
  ```
- **Parallel** independent fetches:
  ```ts
  const [artist, albums] = await Promise.all([getArtist(u), getAlbums(u)])  // allSettled if one may fail
  ```

### Streaming with Suspense

```tsx
import { Suspense } from 'react'
export default function Page() {
  return <>
    <Header />
    <Suspense fallback={<Skeleton />}><BlogList /></Suspense>  {/* async; streams in */}
  </>
}
```
`loading.js` auto-wraps the whole segment. **Caveat:** a *layout* reading runtime data (`cookies()`, uncached fetch) blocks nav — wrap that read in its own `<Suspense>` or move to `page`.

Stream a promise into a Client Component with `use()`:
```tsx
// Server page — DON'T await
export default function Page() {
  const posts = getPosts()
  return <Suspense fallback={<Loading/>}><Posts posts={posts} /></Suspense>
}
// Client
'use client'
import { use } from 'react'
export default function Posts({ posts }: { posts: Promise<Post[]> }) {
  return <ul>{use(posts).map(p => <li key={p.id}>{p.title}</li>)}</ul>  // suspends
}
```

Client-side: `use()`, or SWR / TanStack Query.

## 5. Caching (Next 15 defaults)

| Thing | Next 15 default | Opt in/out |
|---|---|---|
| `fetch()` | **NOT cached** | `cache: 'force-cache'`, `next: { revalidate: N }`, `next: { tags }` |
| GET Route Handlers | **dynamic** | `export const dynamic = 'force-static'` or `revalidate = N` |

```tsx
fetch(url, { cache: 'force-cache' })          // cache forever
fetch(url, { next: { revalidate: 3600 } })    // ISR
fetch(url, { next: { tags: ['posts'] } })     // tag for on-demand invalidation
```

Route segment config:
```ts
export const dynamic = 'auto'        // 'force-dynamic' | 'force-static' | 'error'
export const revalidate = false      // false | 0 | seconds
export const runtime = 'nodejs'      // | 'edge'
```

On-demand revalidation (in a Server Action / route handler):
```ts
import { revalidatePath, revalidateTag, unstable_cache } from 'next/cache'
revalidatePath('/blog')
revalidatePath('/blog/[slug]', 'page')   // pattern needs 'page'|'layout'
revalidateTag('posts')                    // Next 15: single-arg

const getCachedUser = unstable_cache(async (id) => db.user.find(id), ['user'], { tags: ['user'], revalidate: 60 })
```
**[Next 16]** `revalidateTag(tag, 'max')` two-arg + new `updateTag(tag)` (immediate); `unstable_cache` → `use cache` + `cacheTag()`/`cacheLife()`.

## 6. Rendering: static / dynamic / PPR

- **Static (default):** prerendered at build/revalidate.
- **Dynamic:** triggered by `cookies()`/`headers()`/`searchParams`/`draftMode()`/uncached fetch/`force-dynamic`.
- **Streaming:** Suspense streams dynamic chunks after the static shell.

**Partial Prerendering (PPR)** — static shell + streamed dynamic holes (Next 15 experimental):
```ts
// next.config.ts
const nextConfig = { experimental: { ppr: 'incremental' } }
```
```tsx
export const experimental_ppr = true
export default function Page() {
  return <><StaticHeader /><Suspense fallback={<Skeleton/>}><DynamicCart /></Suspense></>
}
```
**[Next 16]** collapses PPR + `dynamicIO` into `cacheComponents: true` (PPR by default) + `use cache`.

## 7. Route handlers (`app/api/.../route.ts`)

```ts
import { type NextRequest } from 'next/server'
export async function GET(request: NextRequest) {
  const q = request.nextUrl.searchParams.get('query')
  return Response.json(await fetch('https://api/blog').then(r => r.json()))
}
export async function POST(request: Request) {
  const body = await request.json()                 // or request.formData()
  return Response.json({ ok: true }, { status: 201 })
}
// dynamic segment — params is a Promise
export async function GET(_req: Request, { params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params
}
export const dynamic = 'force-static'   // GET is dynamic by default in 15; opt into caching
```

Cookies/headers (async in 15):
```ts
import { cookies, headers } from 'next/headers'
const store = await cookies(); store.get('token'); store.set('b', '1')
const referer = (await headers()).get('referer')
```

## 8. Server Actions (`"use server"`)

```ts
// app/actions.ts — importable into client components
'use server'
import { revalidatePath } from 'next/cache'
import { redirect } from 'next/navigation'

export async function createUser(formData: FormData) {
  const session = await auth()                       // ALWAYS authz inside the action
  if (!session?.user) throw new Error('Unauthorized')
  await db.user.create({ data: { name: formData.get('name') as string } })
  revalidatePath('/users'); redirect('/users')
}
```

Bind extra args: `updateUser.bind(null, userId)`.

`useActionState` (React 19) — pending + validation:
```tsx
'use client'
import { useActionState } from 'react'
export function Signup() {
  const [state, formAction, pending] = useActionState(createUser, { message: '' })
  return <form action={formAction}>
    <input name="email" required />
    <p aria-live="polite">{state?.message}</p>
    <button disabled={pending}>Sign up</button>
  </form>
}
```
Action signature with `useActionState`: `(prevState, formData) => nextState`:
```ts
'use server'
export async function createUser(prev: any, formData: FormData) {
  const parsed = schema.safeParse({ email: formData.get('email') })
  if (!parsed.success) return { errors: parsed.error.flatten().fieldErrors }
}
```
`useFormStatus()` (from `react-dom`) for a submit button; `useOptimistic` for optimistic UI. **Security:** authenticate/authorize inside every action; never trust params.

## 9. Metadata & SEO

```tsx
import type { Metadata } from 'next'
export const metadata: Metadata = { title: 'Home', description: '...' }

// dynamic — Server Components only; params is a Promise
export async function generateMetadata({ params }: { params: Promise<{ id: string }> }): Promise<Metadata> {
  const { id } = await params
  const product = await fetch(`https://api/${id}`).then(r => r.json())
  return { title: product.title, openGraph: { images: ['/og.jpg'] } }
}
```
Title template in layout:
```tsx
export const metadata: Metadata = {
  title: { template: '%s | Acme', default: 'Acme' },
  metadataBase: new URL('https://acme.com'),
}
```
File-based (override config object): `favicon.ico`, `icon.tsx`, `apple-icon.tsx`, `opengraph-image.tsx` (`ImageResponse` from `next/og`), `sitemap.ts`, `robots.ts`. Viewport/themeColor via separate `viewport`/`generateViewport` export.

## 10. Images, fonts, links

```tsx
import Image from 'next/image'
import Profile from './profile.png'           // static import → dims + blur inferred
<Image src={Profile} alt="Author" placeholder="blur" priority />   // priority = LCP image
<Image src="/p.png" alt="" width={500} height={500} />             // local/remote needs dims or fill
<div style={{ position:'relative' }}>
  <Image src="https://cdn/p.png" alt="" fill sizes="(max-width:768px) 100vw, 50vw" />
</div>
```
Remote images need `images.remotePatterns` in `next.config`.

```tsx
import { Geist } from 'next/font/google'
const geist = Geist({ subsets: ['latin'], variable: '--font-geist' })   // variable for Tailwind
export default function RootLayout({ children }) {
  return <html className={geist.variable}><body>{children}</body></html>
}
```
`next/link` prefetches on viewport/hover; `useRouter()` from `next/navigation` for programmatic nav.

## 11. Parallel & intercepting routes (modal pattern)

```tsx
// app/layout.tsx — @auth folder becomes a prop
export default function Layout({ children, auth }: { children: React.ReactNode; auth: React.ReactNode }) {
  return <>{children}{auth}</>
}
// app/@auth/default.tsx → return null
// app/@auth/(.)login/page.tsx → intercept /login as a modal: <Modal><Login /></Modal>
// app/login/page.tsx → full page for direct visit/refresh
// close via router.back()
```

## 12. Performance & DX

- `"use client"` boundaries auto-split. Lazy-load heavy client components:
  ```tsx
  import dynamic from 'next/dynamic'
  const Chart = dynamic(() => import('./Chart'), { ssr: false, loading: () => <Skeleton/> })
  ```
- Stream slow data in `<Suspense>`; keep `"use client"` at leaves; render providers deep; parallelize fetches; tag-revalidate for targeted invalidation; PPR for static shell + dynamic stream.

## 13. Project structure (Next-recommended)

`src/` dir; `app/` for routing only; colocate via `_folder`; organize with `(group)`; `@/*` alias in `tsconfig`. Full feature-based architecture in `architecture.md`.
