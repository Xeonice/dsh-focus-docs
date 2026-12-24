# Kijun 3.1.0 / Queue

Use `Queue` from `@douglas-agent/kijun` with React 19. Select a task or resource by stable ID. Keep focus and details in sync. Keep short status words intact. Clear search, filters and selection when the access scope changes.

## Queue example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { useId, useState } from 'react'
import { Queue, SplitView } from '@douglas-agent/kijun'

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

## Public Queue properties in 3.1.0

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

Storybook IDs: `kijun-queue--default`, `kijun-queue--keyboard`, `kijun-queue--long-name`, `kijun-queue--grouped`.

```sh
npx --no-install kijun show Queue --json
npx --no-install kijun show kijun-queue--default --json
```
