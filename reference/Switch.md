# dsh Focus 2.3.0 / Switch

Use `Switch` from `@dsh/focus` with React 19. Apply a reversible, low-risk binary setting immediately.

## Switch example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Switch } from '@dsh/focus'

export function SwitchExample() {
  return <Switch label="显示行号" />
}
```

## Public Switch properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `defaultChecked` (optional) accepts `boolean`.
- `checked` (optional) accepts `boolean`.
- `disabled` (optional) accepts `boolean`.
- `onChange` (optional) accepts `ChangeEventHandler<HTMLInputElement, HTMLInputElement>`.
- `label` (required) accepts `string`.

## Check Switch locally

Storybook IDs: `focus-switch--default`, `focus-switch--off`, `focus-switch--locked`.

```sh
npx --no-install dsh-focus show Switch --json
npx --no-install dsh-focus show focus-switch--default --json
```
