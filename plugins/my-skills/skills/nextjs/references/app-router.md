# App Router Patterns

## Parallel Routes

Use `@slot` convention for rendering multiple pages in the same layout simultaneously:

```
app/
├── @modal/
│   └── photo/[id]/page.tsx
├── layout.tsx   ← receives modal as prop
└── page.tsx
```

```tsx
// app/layout.tsx
export default function Layout({ children, modal }) {
  return (
    <>
      {children}
      {modal}
    </>
  )
}
```

## Intercepting Routes

Use `(.)`, `(..)`, `(..)(..)`, `(...)` to intercept routes and show them in a different context (e.g., modal):

```
app/
├── feed/page.tsx
├── photo/[id]/page.tsx
└── feed/
    └── (..)photo/[id]/page.tsx   ← intercepts /photo/:id when navigating from /feed
```

## Route Handlers

```ts
// app/api/posts/route.ts
import { NextRequest, NextResponse } from 'next/server'

export async function GET(req: NextRequest) {
  const { searchParams } = req.nextUrl
  const id = searchParams.get('id')
  return NextResponse.json({ id })
}

export async function POST(req: NextRequest) {
  const body = await req.json()
  return NextResponse.json({ created: body }, { status: 201 })
}
```

## Middleware

```ts
// middleware.ts (root)
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  const token = request.cookies.get('token')
  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url))
  }
  return NextResponse.next()
}

export const config = {
  matcher: ['/dashboard/:path*'],
}
```
