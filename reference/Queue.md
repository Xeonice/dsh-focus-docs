# dsh Focus 2.3.2 / Queue

Use `Queue` from `@dsh/focus` with React 19. Select a task or resource with the keyboard while keeping the list in view.

## Queue example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { useId, useState } from 'react'
import { Queue, SplitView } from '@dsh/focus'

const rows = [
  { id: 'a', title: '校对名称', subtitle: '示例一', status: '待处理' },
  { id: 'b', title: '确认范围', subtitle: '示例二', status: '已完成' },
]

export function InspectQueue() {
  const [value, setValue] = useState(rows[0].id)
  const panel = useId()
  const selected = rows.find((row) => row.id === value)
  return (
    <SplitView
      label="任务详情"
      panelId={panel}
      queue={
        <Queue
          label="任务"
          controls={panel}
          items={rows}
          value={value}
          onChange={setValue}
        />
      }
    >
      {selected?.title}
    </SplitView>
  )
}
```

## Public Queue properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `value` (required) accepts `string`.
- `onChange` (required) accepts `(value: string) => void`.
- `groups` (optional) accepts `readonly { id: string; heading: ReactNode; }[]`.
- `statusPlacement` (optional) accepts `"inline" | "end" | "group"`. Default: `'inline'`.
- `controls` (optional) accepts `string`.
- `itemClassName` (optional) accepts `string`.
- `shortcuts` (optional) accepts `boolean`. Default: `false`.
- `items` (required) accepts `readonly QueueItemData[]`.

## Check Queue locally

Storybook IDs: `focus-queue--default`, `focus-queue--keyboard`, `focus-queue--long-name`, `focus-queue--grouped`.

```sh
npx --no-install dsh-focus show Queue --json
npx --no-install dsh-focus show focus-queue--default --json
```
