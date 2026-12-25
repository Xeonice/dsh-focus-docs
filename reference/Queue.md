# Kijun 3.4.1 / Queue

Use `Queue` from `@douglas-agent/kijun` with React 19. Select by stable ID. Distinguish duplicate names with a short resource alias, applicant and ticket. Keep meta to one time and use statusPlacement="end" for an intact status. Clear search, filters and selection on scope changes. A changing selection must never retarget an open approval.

## Queue example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { useId, useState } from 'react'
import { Queue, SplitView } from '@douglas-agent/kijun'

const rows = [
  { id: 'a', title: '报表甲', subtitle: '成员一 · T-01', meta: '15:00', status: '待审批' },
  { id: 'b', title: '报表乙', subtitle: '成员二 · T-02', meta: '16:00', status: '待审批' },
]

export function InspectQueue() {
  const [value, setValue] = useState(rows[0].id)
  const panel = useId()
  const selected = rows.find((row) => row.id === value)
  return (
    <SplitView
      label="申请详情"
      panelId={panel}
      queue={
        <Queue
          label="待审申请与截止时间"
          statusPlacement="end"
          controls={panel}
          items={rows}
          value={value}
          onChange={setValue}
        />
      }
    >
      {selected && (
        <span>
          {selected.title} · {selected.subtitle} · 审批截止 {selected.meta}
        </span>
      )}
    </SplitView>
  )
}
```

## Public Queue properties in 3.4.1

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
