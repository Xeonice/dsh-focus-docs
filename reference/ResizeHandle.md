# Kijun 3.4.0 / ResizeHandle

Use `ResizeHandle` from `@douglas-agent/kijun` with React 19. Resize a pane within bounds with a reset value.

## ResizeHandle example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { ResizeHandle } from '@douglas-agent/kijun'

export function ResizeHandleExample() {
  const [value, setValue] = useState(240)
  return (
    <>
      <ResizeHandle
        label="侧栏宽度"
        value={value}
        min={200}
        max={400}
        defaultValue={240}
        onChange={setValue}
      />
      <output>{value} px</output>
    </>
  )
}
```

## Public ResizeHandle properties in 3.4.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `controls` (optional) accepts `string`.
- `value` (required) accepts `number`.
- `min` (required) accepts `number`.
- `max` (required) accepts `number`.
- `defaultValue` (required) accepts `number`.
- `step` (optional) accepts `number`. Default: `8`.
- `unit` (optional) accepts `"px" | "%"`. Default: `'px'`.
- `onChange` (required) accepts `(width: number) => void`.
- `className` (optional) accepts `string`. Default: `''`.

## Check ResizeHandle locally

Storybook IDs: `kijun-resizehandle--default`, `kijun-resizehandle--bounds`.

```sh
npx --no-install kijun show ResizeHandle --json
npx --no-install kijun show kijun-resizehandle--default --json
```
