# Kijun 3.5.0 / Checkbox

Use `Checkbox` from `@douglas-agent/kijun` with React 19. Select independent options and summarize a partial selection.

## Checkbox example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Checkbox } from '@douglas-agent/kijun'

export function CheckboxExample() {
  return <Checkbox label="只看待处理" />
}
```

## Public Checkbox properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `defaultChecked` (optional) accepts `boolean`.
- `checked` (optional) accepts `boolean`.
- `disabled` (optional) accepts `boolean`.
- `onChange` (optional) accepts `ChangeEventHandler<HTMLInputElement, HTMLInputElement>`.
- `label` (required) accepts `string`.
- `mixed` (optional) accepts `boolean`.

## Check Checkbox locally

Storybook IDs: `kijun-checkbox--default`, `kijun-checkbox--mixed`, `kijun-checkbox--disabled`.

```sh
npx --no-install kijun show Checkbox --json
npx --no-install kijun show kijun-checkbox--default --json
```
