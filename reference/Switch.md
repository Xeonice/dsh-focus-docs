# Kijun 3.2.0 / Switch

Use `Switch` from `@douglas-agent/kijun` with React 19. Apply a reversible, low-risk binary setting immediately.

## Switch example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Switch } from '@douglas-agent/kijun'

export function SwitchExample() {
  return <Switch label="显示行号" />
}
```

## Public Switch properties in 3.2.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `defaultChecked` (optional) accepts `boolean`.
- `checked` (optional) accepts `boolean`.
- `disabled` (optional) accepts `boolean`.
- `onChange` (optional) accepts `ChangeEventHandler<HTMLInputElement, HTMLInputElement>`.
- `label` (required) accepts `string`.

## Check Switch locally

Storybook IDs: `kijun-switch--default`, `kijun-switch--off`, `kijun-switch--locked`.

```sh
npx --no-install kijun show Switch --json
npx --no-install kijun show kijun-switch--default --json
```
