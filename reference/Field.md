# dsh Focus 2.3.3 / Field

Use `Field` from `@dsh/focus` with React 19. Enter a single line of text with a visible label.

## Field example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Field } from '@dsh/focus'

export function FieldExample() {
  return <Field label="名称" hint="输入便于辨认的名称" required />
}
```

## Public Field properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `aria-describedby` (optional) accepts `string`.
- `defaultValue` (optional) accepts `string | number | readonly string[] | undefined`.
- `id` (optional) accepts `string`.
- `disabled` (optional) accepts `boolean`.
- `placeholder` (optional) accepts `string`.
- `readOnly` (optional) accepts `boolean`.
- `required` (optional) accepts `boolean`.
- `value` (optional) accepts `string | number | readonly string[] | undefined`.
- `onChange` (optional) accepts `ChangeEventHandler<HTMLInputElement, HTMLInputElement>`.
- `label` (required) accepts `string`.
- `hint` (optional) accepts `ReactNode`.
- `error` (optional) accepts `string`.
- `hideLabel` (optional) accepts `boolean`.
- `ref` (optional) accepts `Ref<HTMLInputElement> | undefined`.

## Check Field locally

Storybook IDs: `focus-field--default`, `focus-field--invalid`, `focus-field--read-only`, `focus-field--disabled`.

```sh
npx --no-install dsh-focus show Field --json
npx --no-install dsh-focus show focus-field--default --json
```
