# Kijun 3.5.0 / DetailLayout

Use `DetailLayout` from `@douglas-agent/kijun` with React 19. Display an optional context column and a page header with a return link. The column has its own 14px padding and yields space on smaller containers.

## DetailLayout example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { DetailLayout } from '@douglas-agent/kijun'

export function DetailLayoutExample() {
  return (
    <DetailLayout
      header={{ title: '版本详情', back: ['返回列表', '#list'] }}
      context={<p>版本一</p>}
    >
      <p>检查通过</p>
    </DetailLayout>
  )
}
```

## Public DetailLayout properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `header` (optional) accepts `PageHeaderProps`.
- `context` (optional) accepts `ReactNode`.
- `children` (required) accepts `ReactNode`.

## Check DetailLayout locally

Storybook IDs: `kijun-detaillayout--default`, `kijun-detaillayout--narrow`.

```sh
npx --no-install kijun show DetailLayout --json
npx --no-install kijun show kijun-detaillayout--default --json
```
