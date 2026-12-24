# Kijun 3.0.1 / Popconfirm

Use `Popconfirm` from `@douglas-agent/kijun` with React 19. Ask for a quick confirmation near a low-risk action.

## Popconfirm example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Popconfirm } from '@douglas-agent/kijun'

export function PopconfirmExample({ act }: { act: () => void }) {
  return (
    <Popconfirm
      label="清除筛选"
      question="要清除筛选条件吗？"
      confirmLabel="清除"
      onConfirm={act}
    />
  )
}
```

## Public Popconfirm properties in 3.0.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `question` (required) accepts `string`.
- `confirmLabel` (required) accepts `string`.
- `onConfirm` (optional) accepts `() => void`.
- `disabled` (optional) accepts `boolean`.

## Check Popconfirm locally

Storybook IDs: `kijun-popconfirm--default`, `kijun-popconfirm--alternative`.

```sh
npx --no-install kijun show Popconfirm --json
npx --no-install kijun show kijun-popconfirm--default --json
```
