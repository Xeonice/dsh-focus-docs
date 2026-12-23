# dsh Focus 2.3.3 / InputNumber

Use `InputNumber` from `@dsh/focus` with React 19. Enter a numeric value with suitable bounds.

## InputNumber example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { InputNumber } from '@dsh/focus'

export function InputNumberExample() {
  return <InputNumber label="数量" />
}
```

## Public InputNumber properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `name` (optional) accepts `string`.
- `disabled` (optional) accepts `boolean`.
- `required` (optional) accepts `boolean`.
- `hint` (optional) accepts `string`.
- `error` (optional) accepts `string`.
- `id` (optional) accepts `string`.
- `aria-describedby` (optional) accepts `string`.
- `value` (optional) accepts `string | number | null | undefined`.
- `onRawChange` (optional) accepts `(raw: string) => void`.
- `defaultValue` (optional) accepts `number`.
- `min` (optional) accepts `number`.
- `max` (optional) accepts `number`.
- `step` (optional) accepts `number`.
- `onChange` (optional) accepts `(value: number | null) => void`.

## Check InputNumber locally

Storybook IDs: `focus-inputnumber--default`, `focus-inputnumber--alternative`.

```sh
npx --no-install dsh-focus show InputNumber --json
npx --no-install dsh-focus show focus-inputnumber--default --json
```
