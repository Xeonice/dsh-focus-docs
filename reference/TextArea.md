# dsh Focus 2.3.1 / TextArea

Use `TextArea` from `@dsh/focus` with React 19. Enter a multiline request, reason or explanation.

## TextArea example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { TextArea } from '@dsh/focus'

export function TextAreaExample() {
  return <TextArea label="原因" required />
}
```

## Public TextArea properties in 2.3.1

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

Storybook IDs: `focus-textarea--default`, `focus-textarea--error`.

```sh
npx --no-install dsh-focus show TextArea --json
npx --no-install dsh-focus show focus-textarea--default --json
```
