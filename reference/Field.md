# Kijun 3.2.0 / Field

Use `Field` from `@douglas-agent/kijun` with React 19. Enter a single line of text with a visible label.

## Field example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Field } from '@douglas-agent/kijun'

export function FieldExample() {
  return <Field label="名称" hint="输入便于辨认的名称" required />
}
```

## Public Field properties in 3.2.0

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

Storybook IDs: `kijun-field--default`, `kijun-field--invalid`, `kijun-field--read-only`, `kijun-field--disabled`.

```sh
npx --no-install kijun show Field --json
npx --no-install kijun show kijun-field--default --json
```
