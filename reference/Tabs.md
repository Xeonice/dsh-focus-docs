# dsh Focus 2.3.1 / Tabs

Use `Tabs` from `@dsh/focus` with React 19. Switch related views of the same entity without losing context.

## Tabs example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { Tabs } from '@dsh/focus'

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

## Public Tabs properties in 2.3.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `value` (required) accepts `string`.
- `onChange` (required) accepts `(value: string) => void`.
- `heading` (optional) accepts `ReactNode`.
- `items` (required) accepts `readonly (Option & { content: ReactNode; })[]`.

## Check Tabs locally

Storybook IDs: `focus-tabs--default`, `focus-tabs--skip-disabled`.

```sh
npx --no-install dsh-focus show Tabs --json
npx --no-install dsh-focus show focus-tabs--default --json
```
