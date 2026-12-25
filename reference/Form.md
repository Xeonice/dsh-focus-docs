# Kijun 3.5.0 / Form

Use `Form` from `@douglas-agent/kijun` with React 19. Group inputs, validation and submission in a labelled form.

## Form example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Form, Field } from '@douglas-agent/kijun'

export function FormExample({ act }: { act: () => void }) {
  return (
    <Form label="编辑名称" onSubmit={act}>
      <Field label="名称" required />
    </Form>
  )
}
```

## Public Form properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `children` (required) accepts `ReactNode`.
- `submitLabel` (optional) accepts `ReactNode`. Default: `'保存'`.
- `submitDisabled` (optional) accepts `boolean`. Default: `false`.
- `submitOpensDialog` (optional) accepts `boolean`. Default: `false`.
- `className` (optional) accepts `string`. Default: `''`.
- `loading` (optional) accepts `boolean`. Default: `false`.
- `onSubmit` (optional) accepts `(data: FormData) => void`.
- `footer` (optional) accepts `ReactNode`.

## Check Form locally

Storybook IDs: `kijun-form--default`, `kijun-form--alternative`, `kijun-form--submit-disabled`.

```sh
npx --no-install kijun show Form --json
npx --no-install kijun show kijun-form--default --json
```
