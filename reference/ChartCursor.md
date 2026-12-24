# Kijun 3.1.0 / ChartCursor

Use `ChartCursor` from `@douglas-agent/kijun` with React 19. Inspect a point or bucket in a chart with keyboard support.

## ChartCursor example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { ChartCursor } from '@douglas-agent/kijun'

export function ChartCursorExample() {
  const [value, setValue] = useState(0)
  return (
    <ChartCursor
      label="每月次数"
      count={3}
      index={value}
      valueText={String([4, 7, 2][value])}
      onInspect={(i) => setValue(i ?? 0)}
    >
      4 · 7 · 2
    </ChartCursor>
  )
}
```

## Public ChartCursor properties in 3.1.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `count` (required) accepts `number`.
- `index` (required) accepts `number`.
- `valueText` (required) accepts `string`.
- `scale` (optional) accepts `"point" | "band"`. Default: `'point'`.
- `onInspect` (required) accepts `(index: number | null) => void`.
- `children` (required) accepts `ReactNode`.
- `className` (optional) accepts `string`. Default: `''`.
- `style` (optional) accepts `CSSProperties`.

## Check ChartCursor locally

Storybook IDs: `kijun-chartcursor--default`, `kijun-chartcursor--first-point`.

```sh
npx --no-install kijun show ChartCursor --json
npx --no-install kijun show kijun-chartcursor--default --json
```
