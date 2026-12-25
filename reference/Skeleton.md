# Kijun 3.4.0 / Skeleton

Use `Skeleton` from `@douglas-agent/kijun` with React 19. Reserve space while the initial response loads.

## Skeleton example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Skeleton } from '@douglas-agent/kijun'

export function SkeletonExample() {
  return <Skeleton />
}
```

## Public Skeleton properties in 3.4.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `rows` (optional) accepts `number`. Default: `3`.
- `label` (optional) accepts `string`. Default: `'正在加载'`.

## Check Skeleton locally

Storybook IDs: `kijun-skeleton--default`, `kijun-skeleton--loaded`.

```sh
npx --no-install kijun show Skeleton --json
npx --no-install kijun show kijun-skeleton--default --json
```
