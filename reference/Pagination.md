# Kijun 3.0.0 / Pagination

Use `Pagination` from `@douglas-agent/kijun` with React 19. Move through pages of items.

## Pagination example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Pagination } from '@douglas-agent/kijun'

export function PaginationExample() {
  return <Pagination total={48} />
}
```

## Public Pagination properties in 3.0.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `total` (required) accepts `number`.
- `pageSize` (optional) accepts `number`. Default: `10`.
- `page` (optional) accepts `number`.
- `defaultPage` (optional) accepts `number`. Default: `1`.
- `onChange` (optional) accepts `(page: number) => void`.
- `label` (optional) accepts `string`. Default: `'分页'`.

## Check Pagination locally

Storybook IDs: `kijun-pagination--default`, `kijun-pagination--alternative`.

```sh
npx --no-install kijun show Pagination --json
npx --no-install kijun show kijun-pagination--default --json
```
