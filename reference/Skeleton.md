# dsh Focus 2.3.3 / Skeleton

Use `Skeleton` from `@dsh/focus` with React 19. Reserve space while the initial response loads.

## Skeleton example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Skeleton } from '@dsh/focus'

export function SkeletonExample() {
  return <Skeleton />
}
```

## Public Skeleton properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `rows` (optional) accepts `number`. Default: `3`.
- `label` (optional) accepts `string`. Default: `'正在加载'`.

## Check Skeleton locally

Storybook IDs: `focus-skeleton--default`, `focus-skeleton--loaded`.

```sh
npx --no-install dsh-focus show Skeleton --json
npx --no-install dsh-focus show focus-skeleton--default --json
```
