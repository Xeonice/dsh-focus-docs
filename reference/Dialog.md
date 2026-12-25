# Kijun 3.4.0 / Dialog

Use `Dialog` from `@douglas-agent/kijun` with React 19. Confirm a decision in a modal. Backdrop dismissal requests cancellation by default. Set dismissOnBackdrop to false to disable that path. If the focused control is disabled, hidden or removed, focus returns to the title. The ReviewReason example preserves an editable reason when the dialog closes. Set scope to a stable key derived from the actor, project, environment, request and revision. When this identity changes, React remounts ReasonDraft and clears the text. Clear one-time confirmation words on close.

## Dialog example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { Button, Dialog, TextArea } from '@douglas-agent/kijun'

// Mount one editor per request revision. A changed scope starts a fresh draft.
export function ReviewReason({ scope }: { scope: string }) {
  return <ReasonDraft key={scope} />
}

function ReasonDraft() {
  const [open, setOpen] = useState(false)
  const [reason, setReason] = useState('')
  const close = () => setOpen(false)
  return (
    <>
      <Button aria-haspopup="dialog" onClick={() => setOpen(true)}>
        填写审批原因
      </Button>
      <Dialog
        open={open}
        title="审批原因"
        onClose={close}
        dismissOnBackdrop={false}
        description="关闭后保留当前请求的草稿。"
        footer={<Button onClick={close}>返回</Button>}
      >
        <TextArea
          label="原因"
          value={reason}
          onChange={(event) => setReason(event.target.value)}
        />
      </Dialog>
    </>
  )
}
```

## Public Dialog properties in 3.4.0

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

Storybook IDs: `kijun-dialog--default`, `kijun-dialog--typed`, `kijun-dialog--busy`, `kijun-dialog--draft`, `kijun-dialog--receipt-recovery`.

```sh
npx --no-install kijun show Dialog --json
npx --no-install kijun show kijun-dialog--default --json
```
