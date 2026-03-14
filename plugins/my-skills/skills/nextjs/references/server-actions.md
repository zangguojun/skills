# Server Actions Patterns

## Form Handling with useActionState

```tsx
'use client'
import { useActionState } from 'react'
import { createPost } from './actions'

export function PostForm() {
  const [state, action, isPending] = useActionState(createPost, null)

  return (
    <form action={action}>
      <input name="title" />
      {state?.error && <p>{state.error}</p>}
      <button disabled={isPending}>
        {isPending ? 'Saving...' : 'Save'}
      </button>
    </form>
  )
}
```

```ts
// actions.ts
'use server'
export async function createPost(prevState: any, formData: FormData) {
  const title = formData.get('title') as string
  if (!title) return { error: 'Title is required' }
  await db.post.create({ data: { title } })
  revalidatePath('/posts')
  return { success: true }
}
```

## Optimistic Updates

```tsx
'use client'
import { useOptimistic } from 'react'
import { toggleLike } from './actions'

export function LikeButton({ post }) {
  const [optimisticLiked, setOptimisticLiked] = useOptimistic(post.liked)

  return (
    <form action={async () => {
      setOptimisticLiked(l => !l)
      await toggleLike(post.id)
    }}>
      <button type="submit">{optimisticLiked ? '❤️' : '🤍'}</button>
    </form>
  )
}
```

## Revalidation

```ts
'use server'
import { revalidatePath, revalidateTag } from 'next/cache'

// Revalidate a specific path
revalidatePath('/posts')
revalidatePath('/posts/[slug]', 'page')

// Revalidate by cache tag
revalidateTag('posts')

// Tag a fetch
fetch('/api/posts', { next: { tags: ['posts'] } })
```
