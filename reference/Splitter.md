# Kijun 3.0.0 / Splitter

Use `Splitter` from `@douglas-agent/kijun` with React 19. Resize adjacent panels with a labelled divider.

## Splitter example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Splitter } from '@douglas-agent/kijun'

export function SplitterExample() {
  return <Splitter label="调整面板" first="列表" second="详情" />
}
```

## Public Splitter properties in 3.0.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `first` (required) accepts `ReactNode`.
- `second` (required) accepts `ReactNode`.
- `value` (optional) accepts `number`.
- `defaultValue` (optional) accepts `number`. Default: `40`.
- `min` (optional) accepts `number`. Default: `20`.
- `max` (optional) accepts `number`. Default: `80`.
- `onChange` (optional) accepts `(value: number) => void`.

## Check Splitter locally

Storybook IDs: `kijun-splitter--default`, `kijun-splitter--alternative`.

```sh
npx --no-install kijun show Splitter --json
npx --no-install kijun show kijun-splitter--default --json
```
