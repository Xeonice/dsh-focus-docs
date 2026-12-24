# Kijun 3.2.0 / IconButton

Use `IconButton` from `@douglas-agent/kijun` with React 19. Give an icon-only action a name that screen readers can announce.

## IconButton example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { IconButton, Icon } from '@douglas-agent/kijun'

export function IconButtonExample({ act }: { act: () => void }) {
  return (
    <IconButton label="搜索" onClick={act}>
      <Icon name="Search" />
    </IconButton>
  )
}
```

## Public IconButton properties in 3.2.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `onClick` (optional) accepts `MouseEventHandler<HTMLButtonElement>`.
- `aria-pressed` (optional) accepts `"false" | "mixed" | "true" | boolean | undefined`.
- `disabled` (optional) accepts `boolean`.
- `type` (optional) accepts `"submit" | "reset" | "button"`.
- `ref` (optional) accepts `Ref<HTMLButtonElement> | undefined`.
- `variant` (optional) accepts `"primary" | "secondary" | "quiet" | "danger"`. Default: `'quiet'`.
- `size` (optional) accepts `"sm" | "md"`.
- `loading` (optional) accepts `boolean`.
- `label` (required) accepts `string`.

## Check IconButton locally

Storybook IDs: `kijun-iconbutton--default`, `kijun-iconbutton--toggle`, `kijun-iconbutton--disabled`.

```sh
npx --no-install kijun show IconButton --json
npx --no-install kijun show kijun-iconbutton--default --json
```
