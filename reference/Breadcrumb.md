# dsh Focus 2.3.3 / Breadcrumb

Use `Breadcrumb` from `@dsh/focus` with React 19. Show the hierarchy leading to the current page.

## Breadcrumb example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Breadcrumb } from '@dsh/focus'

export function BreadcrumbExample() {
  return <Breadcrumb items={[{ label: '首页', href: '/' }, { label: '项目' }]} />
}
```

## Public Breadcrumb properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `items` (required) accepts `readonly { label: string; href?: string | undefined; }[]`.
- `label` (optional) accepts `string`. Default: `'面包屑'`.

## Check Breadcrumb locally

Storybook IDs: `focus-breadcrumb--default`, `focus-breadcrumb--alternative`.

```sh
npx --no-install dsh-focus show Breadcrumb --json
npx --no-install dsh-focus show focus-breadcrumb--default --json
```
