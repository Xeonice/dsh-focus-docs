# dsh Focus 2.3.3 / Splitter

Use `Splitter` from `@dsh/focus` with React 19. Resize adjacent panels with a labelled divider.

## Splitter example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Splitter } from '@dsh/focus'

export function SplitterExample() {
  return <Splitter label="调整面板" first="列表" second="详情" />
}
```

## Public Splitter properties in 2.3.3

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

Storybook IDs: `focus-splitter--default`, `focus-splitter--alternative`.

```sh
npx --no-install dsh-focus show Splitter --json
npx --no-install dsh-focus show focus-splitter--default --json
```
