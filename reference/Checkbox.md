# dsh Focus 2.3.3 / Checkbox

Use `Checkbox` from `@dsh/focus` with React 19. Select independent options and summarize a partial selection.

## Checkbox example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Checkbox } from '@dsh/focus'

export function CheckboxExample() {
  return <Checkbox label="只看待处理" />
}
```

## Public Checkbox properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `defaultChecked` (optional) accepts `boolean`.
- `checked` (optional) accepts `boolean`.
- `disabled` (optional) accepts `boolean`.
- `onChange` (optional) accepts `ChangeEventHandler<HTMLInputElement, HTMLInputElement>`.
- `label` (required) accepts `string`.
- `mixed` (optional) accepts `boolean`.

## Check Checkbox locally

Storybook IDs: `focus-checkbox--default`, `focus-checkbox--mixed`, `focus-checkbox--disabled`.

```sh
npx --no-install dsh-focus show Checkbox --json
npx --no-install dsh-focus show focus-checkbox--default --json
```
