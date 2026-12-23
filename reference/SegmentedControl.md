# dsh Focus 2.3.2 / SegmentedControl

Use `SegmentedControl` from `@dsh/focus` with React 19. Switch between a short set of mutually exclusive filters.

## SegmentedControl example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { SegmentedControl } from '@dsh/focus'

export function SegmentedControlExample() {
  const [value, setValue] = useState('all')
  return (
    <SegmentedControl
      label="筛选"
      value={value}
      onChange={setValue}
      options={[
        { value: 'all', label: '全部' },
        { value: 'open', label: '待处理' },
      ]}
    />
  )
}
```

## Public SegmentedControl properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `value` (required) accepts `string`.
- `onChange` (required) accepts `(value: string) => void`.
- `options` (required) accepts `readonly (Option & { count?: number | undefined; })[]`.
- `name` (optional) accepts `string`.

## Check SegmentedControl locally

Storybook IDs: `focus-segmentedcontrol--default`, `focus-segmentedcontrol--unavailable`.

```sh
npx --no-install dsh-focus show SegmentedControl --json
npx --no-install dsh-focus show focus-segmentedcontrol--default --json
```
