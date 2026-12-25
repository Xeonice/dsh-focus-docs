# Kijun 3.4.1 / Flex

Use `Flex` from `@douglas-agent/kijun` with React 19. Align controls on one axis. Use as="span" inside a Button for non-interactive inline labels. Check the visible text color on the actual selected background in both themes.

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

## Public Flex properties in 3.4.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `as` (optional) accepts `"div" | "span"`. Default: `'div'`.
- `gap` (optional) accepts `0 | 4 | 8 | 12 | 16 | 20 | 24 | 32`. Default: `12`.
- `vertical` (optional) accepts `boolean`. Default: `false`.
- `wrap` (optional) accepts `boolean`.
- `align` (optional) accepts `"center" | "start" | "end" | "stretch" | "baseline"`. Default: `'center'`.
- `justify` (optional) accepts `"start" | "center" | "end" | "space-between"`. Default: `'start'`.
- `className` (optional) accepts `string`. Default: `''`.

## Check Flex locally

Storybook IDs: `kijun-flex--default`, `kijun-flex--alternative`, `kijun-flex--cards`, `kijun-flex--selected-label`.

```sh
npx --no-install kijun show Flex --json
npx --no-install kijun show kijun-flex--default --json
```
