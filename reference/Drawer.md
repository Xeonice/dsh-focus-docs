# dsh Focus 2.3.2 / Drawer

Use `Drawer` from `@dsh/focus` with React 19. Inspect details without losing the underlying list. Backdrop dismissal defaults to cancellation.

## Drawer example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { Drawer, Button } from '@dsh/focus'

export function DrawerExample() {
  const [value, setValue] = useState(false)
  return (
    <>
      <Button onClick={() => setValue(true)}>查看详情</Button>
      <Drawer open={value} onChange={setValue} title="详情">
        只读摘要
      </Drawer>
    </>
  )
}
```

## Public Drawer properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `className` (optional) accepts `string`.
- `customHeader` (optional) accepts `boolean`.
- `initialFocus` (optional) accepts `{ readonly current: HTMLElement | null; }`.
- `label` (optional) accepts `string`.
- `title` (required) accepts `string`.
- `description` (optional) accepts `string`.
- `children` (required) accepts `ReactNode`.
- `footer` (optional) accepts `ReactNode`.
- `placement` (optional) accepts `"start" | "end"`. Default: `'end'`.
- `open` (optional) accepts `boolean`.
- `dismissOnBackdrop` (optional) accepts `boolean`.
- `busy` (optional) accepts `boolean`.
- `onChange` (optional) accepts `(open: boolean) => void`.

## Check Drawer locally

Storybook IDs: `focus-drawer--default`, `focus-drawer--alternative`.

```sh
npx --no-install dsh-focus show Drawer --json
npx --no-install dsh-focus show focus-drawer--default --json
```
