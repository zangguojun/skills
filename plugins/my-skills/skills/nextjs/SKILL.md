---
name: nextjs
description: Best practices for building Next.js apps with App Router, server components, server actions, and routing
version: 1.0.0
license: MIT
---

Use Next.js App Router patterns for all new projects. Default to React Server Components (RSC) unless client interactivity is needed.

## App Router Conventions

- `app/` directory for all routes
- `page.tsx` — route UI, always a Server Component by default
- `layout.tsx` — shared UI wrapper, persists across navigations
- `loading.tsx` — Suspense boundary UI
- `error.tsx` — error boundary UI (must be `'use client'`)
- `not-found.tsx` — 404 UI
- `route.ts` — API endpoint (replaces `pages/api/`)

## Server vs Client Components

Default to Server Components. Add `'use client'` only when you need:
- `useState`, `useEffect`, or other React hooks
- Browser APIs (`window`, `document`)
- Event listeners

```tsx
// Server Component (default) — no directive needed
async function Page() {
  const data = await fetch('...') // direct async/await
  return <div>{data}</div>
}

// Client Component
'use client'
import { useState } from 'react'
export function Counter() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>
}
```

## Data Fetching

Fetch data in Server Components directly with `async/await`. Use `cache` and `revalidate` options:

```tsx
// Cached (default)
const data = await fetch('/api/data')

// Revalidate every 60s
const data = await fetch('/api/data', { next: { revalidate: 60 } })

// No cache
const data = await fetch('/api/data', { cache: 'no-store' })
```

For database access, use server-only utilities:

```tsx
import 'server-only'
import { db } from '@/lib/db'

export async function getUser(id: string) {
  return db.user.findUnique({ where: { id } })
}
```

## Server Actions

Use Server Actions for mutations. Define with `'use server'` directive:

```tsx
// app/actions.ts
'use server'
import { revalidatePath } from 'next/cache'

export async function createPost(formData: FormData) {
  const title = formData.get('title') as string
  await db.post.create({ data: { title } })
  revalidatePath('/posts')
}

// Usage in a Server Component form
<form action={createPost}>
  <input name="title" />
  <button type="submit">Create</button>
</form>
```

## Routing

```
app/
├── page.tsx              → /
├── about/page.tsx        → /about
├── blog/
│   ├── page.tsx          → /blog
│   └── [slug]/page.tsx   → /blog/:slug
├── (marketing)/          → route group, no URL segment
│   └── landing/page.tsx  → /landing
└── @modal/               → parallel route slot
```

Dynamic params are typed via `params` prop:

```tsx
export default function Post({ params }: { params: { slug: string } }) {
  return <h1>{params.slug}</h1>
}
```

## Metadata

```tsx
// Static
export const metadata = { title: 'My App' }

// Dynamic
export async function generateMetadata({ params }) {
  const post = await getPost(params.slug)
  return { title: post.title }
}
```

## References

- [App Router patterns](references/app-router.md)
- [Server Actions patterns](references/server-actions.md)
