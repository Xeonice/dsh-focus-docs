# dsh Focus 2.3.0 / Dialog

Use `Dialog` from `@dsh/focus` with React 19. Confirm a decision in a modal. Backdrop dismissal requests cancellation by default. Set dismissOnBackdrop to false to disable that path. Keep an editable reason in parent state scoped to the request and version. Clear one-time confirmation words on close.

## Dialog example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { Button, Dialog } from '@dsh/focus'

export function InspectRequest() {
  const [open, setOpen] = useState(false)
  return (
    <>
      <Button onClick={() => setOpen(true)}>查看申请</Button>
      <Dialog
        open={open}
        title="申请详情"
        onClose={() => setOpen(false)}
        dismissOnBackdrop={false}
      >
        本次查看不会提交变更。
      </Dialog>
    </>
  )
}
```

## Public Dialog properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `open` (required) accepts `boolean`.
- `title` (required) accepts `string`.
- `description` (optional) accepts `string`.
- `children` (optional) accepts `ReactNode`.
- `footer` (optional) accepts `ReactNode`.
- `onClose` (required) accepts `() => void`.
- `initialFocus` (optional) accepts `RefObjectLike`.
- `busy` (optional) accepts `boolean`.
- `closeLabel` (optional) accepts `string`. Default: `'关闭'`.
- `className` (optional) accepts `string`.
- `customHeader` (optional) accepts `boolean`. Default: `false`.
- `placement` (optional) accepts `"center" | "start" | "end"`. Default: `'center'`.
- `dismissOnBackdrop` (optional) accepts `boolean`. Default: `true`.

## Check Dialog locally

Storybook IDs: `focus-dialog--default`, `focus-dialog--typed`, `focus-dialog--busy`, `focus-dialog--draft`.

```sh
npx --no-install dsh-focus show Dialog --json
npx --no-install dsh-focus show focus-dialog--default --json
```
