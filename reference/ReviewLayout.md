# Kijun 3.4.1 / ReviewLayout

Use `ReviewLayout` from `@douglas-agent/kijun` with React 19. Navigate pending items and inspect evidence, actions and results. Restore focus after removing a trigger. Projects determine permissions and effects.

## ReviewLayout example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { ReviewLayout } from '@douglas-agent/kijun'

export function ReviewLayoutExample() {
  const [value, setValue] = useState('one')
  return (
    <ReviewLayout
      label="审阅队列"
      items={[
        { id: 'one', title: '记录一', href: '#one' },
        { id: 'two', title: '记录二', href: '#two' },
      ]}
      value={value}
      onChange={setValue}
    >
      <p>{value}</p>
    </ReviewLayout>
  )
}
```

## Public ReviewLayout properties in 3.4.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `items` (required) accepts `readonly ReviewItem[]`.
- `value` (optional) accepts `string`.
- `onChange` (required) accepts `(id: string) => void`.
- `description` (optional) accepts `ReactNode`.
- `children` (required) accepts `ReactNode`.
- `actions` (optional) accepts `ReactNode`.
- `result` (optional) accepts `ReactNode`.
- `busy` (optional) accepts `boolean`. Default: `false`.
- `empty` (optional) accepts `ReactNode`.

## Check ReviewLayout locally

Storybook IDs: `kijun-reviewlayout--default`, `kijun-reviewlayout--read-only`, `kijun-reviewlayout--unselected`, `kijun-reviewlayout--empty`.

```sh
npx --no-install kijun show ReviewLayout --json
npx --no-install kijun show kijun-reviewlayout--default --json
```
