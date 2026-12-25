# Kijun 3.4.0 / PageHeader

Use `PageHeader` from `@douglas-agent/kijun` with React 19. Set one 23px main heading on a content page. Include an optional return link, status and actions. QueuePage owns its smaller heading.

## PageHeader example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { PageHeader } from '@douglas-agent/kijun'

export function PageHeaderExample() {
  return (
    <PageHeader title="部署记录" back={['返回列表', '#list']} desc="服务版本与运行状态" />
  )
}
```

## Public PageHeader properties in 3.4.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `title` (required) accepts `ReactNode`.
- `tag` (optional) accepts `ReactNode`.
- `desc` (optional) accepts `ReactNode`.
- `tools` (optional) accepts `ReactNode`.
- `back` (optional) accepts `readonly [label: string, href: string]`.

## Check PageHeader locally

Storybook IDs: `kijun-pageheader--default`, `kijun-pageheader--narrow`.

```sh
npx --no-install kijun show PageHeader --json
npx --no-install kijun show kijun-pageheader--default --json
```
