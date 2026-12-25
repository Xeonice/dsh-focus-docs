# Kijun 3.4.0 / RecordBrowser

Use `RecordBrowser` from `@douglas-agent/kijun` with React 19. Select records with the keyboard and inspect one summary. Filter in the application and restore focus on return.

## RecordBrowser example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { RecordBrowser } from '@douglas-agent/kijun'

export function RecordBrowserExample() {
  const [value, setValue] = useState('one')
  return (
    <RecordBrowser
      label="记录"
      panelLabel="摘要"
      items={[
        { id: 'one', title: '部署一', subtitle: '服务一', status: '完成' },
        { id: 'two', title: '部署二', subtitle: '服务二', status: '完成' },
      ]}
      value={value}
      onChange={setValue}
    >
      {value}
    </RecordBrowser>
  )
}
```

## Public RecordBrowser properties in 3.4.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `panelLabel` (required) accepts `string`.
- `items` (required) accepts `readonly QueueItemData[]`.
- `value` (optional) accepts `string`.
- `onChange` (required) accepts `(id: string) => void`.
- `tools` (optional) accepts `ReactNode`.
- `empty` (optional) accepts `ReactNode`.
- `panelId` (optional) accepts `string`.
- `restoreFocus` (optional) accepts `boolean`. Default: `false`.
- `children` (required) accepts `ReactNode`.

## Check RecordBrowser locally

Storybook IDs: `kijun-recordbrowser--default`, `kijun-recordbrowser--return-to-list`.

```sh
npx --no-install kijun show RecordBrowser --json
npx --no-install kijun show kijun-recordbrowser--default --json
```
