# dsh Focus 2.3.0 / Form

Use `Form` from `@dsh/focus` with React 19. Group inputs, validation and submission in a labelled form.

## Form example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Form, Field } from '@dsh/focus'

export function FormExample({ act }: { act: () => void }) {
  return (
    <Form label="编辑名称" onSubmit={act}>
      <Field label="名称" required />
    </Form>
  )
}
```

## Public Form properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `children` (required) accepts `ReactNode`.
- `submitLabel` (optional) accepts `ReactNode`. Default: `'保存'`.
- `submitDisabled` (optional) accepts `boolean`. Default: `false`.
- `className` (optional) accepts `string`. Default: `''`.
- `loading` (optional) accepts `boolean`. Default: `false`.
- `onSubmit` (optional) accepts `(data: FormData) => void`.
- `footer` (optional) accepts `ReactNode`.

## Check Form locally

Storybook IDs: `focus-form--default`, `focus-form--alternative`, `focus-form--submit-disabled`.

```sh
npx --no-install dsh-focus show Form --json
npx --no-install dsh-focus show focus-form--default --json
```
