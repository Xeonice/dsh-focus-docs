# Kijun 3.4.1 / Menu

Use `Menu` from `@douglas-agent/kijun` with React 19. Navigate a set of named destinations or actions. Preserve visible labels and counts in expanded accessible names. Remove icon-only name overrides when the rail expands or opens in a drawer.

## Menu example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Menu } from '@douglas-agent/kijun'

export function MenuExample() {
  return (
    <Menu
      label="导航"
      items={[
        { label: '摘要', href: '#summary' },
        { label: '记录', href: '#history' },
      ]}
    />
  )
}
```

## Public Menu properties in 3.4.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `arrowNavigation` (optional) accepts `boolean`. Default: `false`.
- `revealCurrent` (optional) accepts `boolean`. Default: `false`.
- `items` (required) accepts `readonly (LinkItem & { icon?: ReactNode; suffix?: ReactNode; accessibleLabel?: string | undefined; content?: ReactNode; })[]`.
- `itemClassName` (optional) accepts `string`.
- `direction` (optional) accepts `"row" | "column"`. Default: `'column'`.
- `onNavigate` (optional) accepts `(href: string, event: MouseEvent<HTMLAnchorElement, MouseEvent>) => void`.
- `className` (optional) accepts `string`. Default: `''`.
- `embedded` (optional) accepts `boolean`. Default: `false`.

## Check Menu locally

Storybook IDs: `kijun-menu--default`, `kijun-menu--alternative`.

```sh
npx --no-install kijun show Menu --json
npx --no-install kijun show kijun-menu--default --json
```
