# Kijun 3.0.0 / Tabs

Use `Tabs` from `@douglas-agent/kijun` with React 19. Switch related views of the same entity without losing context.

## Tabs example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { Tabs } from '@douglas-agent/kijun'

export function TabsExample() {
  const [value, setValue] = useState('summary')
  return (
    <Tabs
      label="信息"
      value={value}
      onChange={setValue}
      items={[
        { value: 'summary', label: '摘要', content: '摘要内容' },
        { value: 'history', label: '记录', content: '历史记录' },
      ]}
    />
  )
}
```

## Public Tabs properties in 3.0.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `value` (required) accepts `string`.
- `onChange` (required) accepts `(value: string) => void`.
- `heading` (optional) accepts `ReactNode`.
- `items` (required) accepts `readonly (Option & { content: ReactNode; })[]`.

## Check Tabs locally

Storybook IDs: `kijun-tabs--default`, `kijun-tabs--skip-disabled`.

```sh
npx --no-install kijun show Tabs --json
npx --no-install kijun show kijun-tabs--default --json
```
