# Kijun 3.1.0 / Breadcrumb

Use `Breadcrumb` from `@douglas-agent/kijun` with React 19. Show the hierarchy leading to the current page.

## Breadcrumb example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Breadcrumb } from '@douglas-agent/kijun'

export function BreadcrumbExample() {
  return <Breadcrumb items={[{ label: '首页', href: '/' }, { label: '项目' }]} />
}
```

## Public Breadcrumb properties in 3.1.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `items` (required) accepts `readonly { label: string; href?: string | undefined; }[]`.
- `label` (optional) accepts `string`. Default: `'面包屑'`.

## Check Breadcrumb locally

Storybook IDs: `kijun-breadcrumb--default`, `kijun-breadcrumb--alternative`.

```sh
npx --no-install kijun show Breadcrumb --json
npx --no-install kijun show kijun-breadcrumb--default --json
```
