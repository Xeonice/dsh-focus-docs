# Kijun 3.5.0 / Dropdown

Use `Dropdown` from `@douglas-agent/kijun` with React 19. Present a list of actions from a labelled trigger. When it filters a list, omit children so the button shows the current choice.

## Dropdown example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { Dropdown } from '@douglas-agent/kijun'

export function DropdownExample() {
  const [value, setValue] = useState('all')
  return (
    <Dropdown
      label="范围"
      items={[
        { value: 'all', label: '全部' },
        { value: 'open', label: '待处理' },
      ]}
      value={value}
      onSelect={setValue}
    />
  )
}
```

## Public Dropdown properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `items` (required) accepts `readonly (ChoiceOption & { icon?: ReactNode; hint?: string | undefined; action?: boolean | undefined; })[]`.
- `value` (optional) accepts `string`.
- `children` (optional) accepts `ReactNode`.
- `header` (optional) accepts `ReactNode`.
- `className` (optional) accepts `string`.
- `variant` (optional) accepts `"secondary" | "quiet"`.
- `align` (optional) accepts `"start" | "end"`.
- `width` (optional) accepts `number`.
- `fixed` (optional) accepts `boolean`.
- `nameFromContent` (optional) accepts `boolean`.
- `onSelect` (optional) accepts `(value: string) => void`.
- `disabled` (optional) accepts `boolean`.

## Check Dropdown locally

Storybook IDs: `kijun-dropdown--default`, `kijun-dropdown--alternative`, `kijun-dropdown--long-menu`.

```sh
npx --no-install kijun show Dropdown --json
npx --no-install kijun show kijun-dropdown--default --json
```
