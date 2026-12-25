# Kijun 3.5.0 / QueuePage

Use `QueuePage` from `@douglas-agent/kijun` with React 19. Use a searchable page queue with a 19px heading, independently scrolling details and controlled selection. Key the reading position by scope and item. One filter sits beside the search field and several get their own row. A string group heading renders as h2. Use SplitView for embedded queues.

## QueuePage example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { QueuePage } from '@douglas-agent/kijun'
export function Inbox() {
  const [query, search] = useState('')
  const [id, select] = useState('r1')
  const items = [
    { id: 'r1', title: '编译', subtitle: '示例项目', status: '运行中' },
    { id: 'r2', title: '检查', subtitle: '示例项目', status: '已完成' },
  ].filter((item) => item.title.includes(query))
  const selected = items.find((item) => item.id === id) ?? items[0]
  return (
    <QueuePage
      title="任务队列"
      panelLabel="任务详情"
      searchLabel="搜索任务"
      scopeKey="sample"
      items={items}
      query={query}
      onQueryChange={search}
      value={selected?.id}
      onChange={select}
      onClear={() => search('')}
    >
      <h2>{selected?.title}</h2>
    </QueuePage>
  )
}
```

## Public QueuePage properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `title` (required) accepts `string`.
- `label` (optional) accepts `string`. Default: `title`.
- `count` (optional) accepts `number`. Default: `items.length`.
- `action` (optional) accepts `ReactNode`.
- `scopeKey` (required) accepts `string`.
- `items` (required) accepts `readonly QueueItemData[]`.
- `value` (optional) accepts `string`.
- `onChange` (required) accepts `(value: string) => void`.
- `searchLabel` (required) accepts `string`.
- `query` (required) accepts `string`.
- `onQueryChange` (required) accepts `(query: string) => void`.
- `filters` (optional) accepts `ReactNode`.
- `onClear` (optional) accepts `() => void`.
- `emptyTitle` (optional) accepts `string`. Default: `'没有匹配的记录'`.
- `emptyDetail` (optional) accepts `string`. Default: `'选择一条记录查看详情'`.
- `groups` (optional) accepts `readonly { id: string; heading: ReactNode; }[]`.
- `statusPlacement` (optional) accepts `"end" | "group" | "inline"`.
- `shortcuts` (optional) accepts `boolean`.
- `footer` (optional) accepts `ReactNode`.
- `panelLabel` (required) accepts `string`.
- `panelId` (optional) accepts `string`.
- `position` (optional) accepts `{ scopeKey: string; value: string; top?: number | undefined; anchorId?: string | undefined; }`.
- `children` (required) accepts `ReactNode`.

## Check QueuePage locally

Storybook IDs: `kijun-queuepage--default`, `kijun-queuepage--filters`, `kijun-queuepage--evidence`, `kijun-queuepage--position`.

```sh
npx --no-install kijun show QueuePage --json
npx --no-install kijun show kijun-queuepage--default --json
```
