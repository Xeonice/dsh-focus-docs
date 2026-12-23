# dsh Focus 2.3.2 / CommandSearch

Use `CommandSearch` from `@dsh/focus` with React 19. Search visible commands and select one result.

## CommandSearch example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { CommandSearch } from '@dsh/focus'

export function CommandSearchExample({ act }: { act: (id: string) => void }) {
  const [value, setValue] = useState('')
  return (
    <CommandSearch
      label="查找命令"
      value={value}
      onChange={setValue}
      items={[
        { id: 'a', label: '查看摘要' },
        { id: 'b', label: '查看记录' },
      ]}
      onSelect={act}
    />
  )
}
```

## Public CommandSearch properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `placeholder` (optional) accepts `string`.
- `hideLabel` (optional) accepts `boolean`.
- `value` (required) accepts `string`.
- `onChange` (required) accepts `(value: string) => void`.
- `items` (required) accepts `readonly { id: string; label: string; detail?: string | undefined; }[]`.
- `onSelect` (required) accepts `(id: string) => void`.
- `selectFirst` (optional) accepts `boolean`. Default: `false`.
- `empty` (optional) accepts `ReactNode`. Default: `'没有匹配结果'`.
- `inputRef` (optional) accepts `RefObject<HTMLInputElement | null>`.

## Check CommandSearch locally

Storybook IDs: `focus-commandsearch--default`, `focus-commandsearch--no-match`.

```sh
npx --no-install dsh-focus show CommandSearch --json
npx --no-install dsh-focus show focus-commandsearch--default --json
```
