# dsh Focus 2.3.0 / Dropdown

Use `Dropdown` from `@dsh/focus` with React 19. Present a list of actions from a labelled trigger.

## Dropdown example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { Dropdown } from '@dsh/focus'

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

## Public Dropdown properties in 2.3.0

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

Storybook IDs: `focus-dropdown--default`, `focus-dropdown--alternative`.

```sh
npx --no-install dsh-focus show Dropdown --json
npx --no-install dsh-focus show focus-dropdown--default --json
```
