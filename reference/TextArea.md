# Kijun 3.5.0 / TextArea

Use `TextArea` from `@douglas-agent/kijun` with React 19. Enter a multiline request, reason or explanation.

## TextArea example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { TextArea } from '@douglas-agent/kijun'

export function TextAreaExample() {
  return <TextArea label="原因" required />
}
```

## Public TextArea properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `aria-describedby` (optional) accepts `string`.
- `id` (optional) accepts `string`.
- `disabled` (optional) accepts `boolean`.
- `maxLength` (optional) accepts `number`.
- `required` (optional) accepts `boolean`.
- `rows` (optional) accepts `number`. Default: `3`.
- `value` (optional) accepts `string | (readonly string[] & string) | undefined`.
- `onChange` (optional) accepts `ChangeEventHandler<HTMLTextAreaElement, HTMLTextAreaElement>`.
- `label` (required) accepts `string`.
- `hint` (optional) accepts `ReactNode`.
- `error` (optional) accepts `string`.
- `ref` (optional) accepts `Ref<HTMLTextAreaElement> | undefined`.
- `showCount` (optional) accepts `boolean`.

## Check TextArea locally

Storybook IDs: `kijun-textarea--default`, `kijun-textarea--error`.

```sh
npx --no-install kijun show TextArea --json
npx --no-install kijun show kijun-textarea--default --json
```
