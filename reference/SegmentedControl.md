# Kijun 3.1.0 / SegmentedControl

Use `SegmentedControl` from `@douglas-agent/kijun` with React 19. Switch between a short set of mutually exclusive filters.

## SegmentedControl example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { SegmentedControl } from '@douglas-agent/kijun'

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

## Public SegmentedControl properties in 3.1.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `value` (required) accepts `string`.
- `onChange` (required) accepts `(value: string) => void`.
- `options` (required) accepts `readonly (Option & { count?: number | undefined; })[]`.
- `name` (optional) accepts `string`.

## Check SegmentedControl locally

Storybook IDs: `kijun-segmentedcontrol--default`, `kijun-segmentedcontrol--unavailable`.

```sh
npx --no-install kijun show SegmentedControl --json
npx --no-install kijun show kijun-segmentedcontrol--default --json
```
