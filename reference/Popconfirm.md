# dsh Focus 2.3.3 / Popconfirm

Use `Popconfirm` from `@dsh/focus` with React 19. Ask for a quick confirmation near a low-risk action.

## Popconfirm example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Popconfirm } from '@dsh/focus'

export function PopconfirmExample({ act }: { act: () => void }) {
  return (
    <Popconfirm
      label="清除筛选"
      question="要清除筛选条件吗？"
      confirmLabel="清除"
      onConfirm={act}
    />
  )
}
```

## Public Popconfirm properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `question` (required) accepts `string`.
- `confirmLabel` (required) accepts `string`.
- `onConfirm` (optional) accepts `() => void`.
- `disabled` (optional) accepts `boolean`.

## Check Popconfirm locally

Storybook IDs: `focus-popconfirm--default`, `focus-popconfirm--alternative`.

```sh
npx --no-install dsh-focus show Popconfirm --json
npx --no-install dsh-focus show focus-popconfirm--default --json
```
