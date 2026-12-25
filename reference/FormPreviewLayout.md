# Kijun 3.4.1 / FormPreviewLayout

Use `FormPreviewLayout` from `@douglas-agent/kijun` with React 19. Supply named fields and a read-only preview. Return a promise for busy locking and use errorField for the first invalid field. Cancel never submits.

## FormPreviewLayout example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { FormPreviewLayout, Field } from '@douglas-agent/kijun'

export function FormPreviewLayoutExample({ act }: { act: () => void }) {
  const [value, setValue] = useState('示例项目')
  return (
    <FormPreviewLayout
      label="编辑名称"
      submitLabel="保存"
      onSubmit={act}
      preview={<p>{value}</p>}
    >
      <Field
        label="显示名称"
        name="title"
        value={value}
        onChange={(event) => setValue(event.target.value)}
      />
    </FormPreviewLayout>
  )
}
```

## Public FormPreviewLayout properties in 3.4.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `status` (optional) accepts `ReactNode`.
- `children` (required) accepts `ReactNode`.
- `preview` (required) accepts `ReactNode`.
- `previewLabel` (optional) accepts `string`. Default: `'预览'`.
- `submitLabel` (required) accepts `ReactNode`.
- `onSubmit` (required) accepts `(data: FormData) => void | Promise<void>`.
- `submitDisabled` (optional) accepts `boolean`.
- `submitOpensDialog` (optional) accepts `boolean`.
- `busy` (optional) accepts `boolean`. Default: `false`.
- `onCancel` (optional) accepts `() => void`.
- `cancelLabel` (optional) accepts `string`. Default: `'取消'`.
- `footer` (optional) accepts `ReactNode`.
- `errorField` (optional) accepts `string`.

## Check FormPreviewLayout locally

Storybook IDs: `kijun-formpreviewlayout--default`, `kijun-formpreviewlayout--server-error`, `kijun-formpreviewlayout--busy`, `kijun-formpreviewlayout--confirm`.

```sh
npx --no-install kijun show FormPreviewLayout --json
npx --no-install kijun show kijun-formpreviewlayout--default --json
```
