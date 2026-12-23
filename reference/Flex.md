# Kijun 3.0.0 / Flex

Use `Flex` from `@douglas-agent/kijun` with React 19. Align a group of controls on a single axis.

## Flex example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Flex } from '@douglas-agent/kijun'

export function FlexExample() {
  return (
    <Flex>
      <span>名称</span>
      <span>状态</span>
    </Flex>
  )
}
```

## Public Flex properties in 3.0.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `gap` (optional) accepts `0 | 4 | 8 | 12 | 16 | 20 | 24 | 32`. Default: `12`.
- `vertical` (optional) accepts `boolean`. Default: `false`.
- `wrap` (optional) accepts `boolean`. Default: `true`.
- `align` (optional) accepts `"center" | "start" | "end" | "stretch" | "baseline"`. Default: `'center'`.
- `justify` (optional) accepts `"start" | "center" | "end" | "space-between"`. Default: `'start'`.
- `className` (optional) accepts `string`. Default: `''`.

## Check Flex locally

Storybook IDs: `kijun-flex--default`, `kijun-flex--alternative`.

```sh
npx --no-install kijun show Flex --json
npx --no-install kijun show kijun-flex--default --json
```
