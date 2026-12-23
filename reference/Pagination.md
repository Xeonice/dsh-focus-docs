# dsh Focus 2.3.1 / Pagination

Use `Pagination` from `@dsh/focus` with React 19. Move through pages of items.

## Pagination example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Pagination } from '@dsh/focus'

export function PaginationExample() {
  return <Pagination total={48} />
}
```

## Public Pagination properties in 2.3.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `total` (required) accepts `number`.
- `pageSize` (optional) accepts `number`. Default: `10`.
- `page` (optional) accepts `number`.
- `defaultPage` (optional) accepts `number`. Default: `1`.
- `onChange` (optional) accepts `(page: number) => void`.
- `label` (optional) accepts `string`. Default: `'分页'`.

## Check Pagination locally

Storybook IDs: `focus-pagination--default`, `focus-pagination--alternative`.

```sh
npx --no-install dsh-focus show Pagination --json
npx --no-install dsh-focus show focus-pagination--default --json
```
