# Kijun 3.4.1 / AccountMenu

Use `AccountMenu` from `@douglas-agent/kijun` with React 19. Display only a 32px avatar in the header. Read the full name and role inside its menu. Pass the same settings to AppShell through account.

## AccountMenu example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { AccountMenu } from '@douglas-agent/kijun'

export function AccountMenuExample() {
  return <AccountMenu name="林宁" role="管理员" />
}
```

## Public AccountMenu properties in 3.4.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `name` (required) accepts `string`.
- `role` (optional) accepts `string`.
- `initials` (optional) accepts `string`.
- `src` (optional) accepts `string`.
- `tone` (optional) accepts `1 | 2 | 3`. Default: `1`.
- `actionLabel` (optional) accepts `string`. Default: `'账户菜单'`.
- `description` (optional) accepts `string`.
- `items` (optional) accepts `readonly (ChoiceOption & { icon?: ReactNode; hint?: string | undefined; action?: boolean | undefined; })[]`.
- `value` (optional) accepts `string`.
- `onSelect` (optional) accepts `(value: string) => void`.

## Check AccountMenu locally

Storybook IDs: `kijun-accountmenu--default`, `kijun-accountmenu--opened`, `kijun-accountmenu--read-only`.

```sh
npx --no-install kijun show AccountMenu --json
npx --no-install kijun show kijun-accountmenu--default --json
```
