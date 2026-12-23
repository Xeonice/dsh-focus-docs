# dsh Focus 2.3.3 / Flex

Use `Flex` from `@dsh/focus` with React 19. Align a group of controls on a single axis.

## Flex example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Flex } from '@dsh/focus'

export function FlexExample() {
  return (
    <Flex>
      <span>名称</span>
      <span>状态</span>
    </Flex>
  )
}
```

## Public Flex properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `gap` (optional) accepts `0 | 4 | 8 | 12 | 16 | 20 | 24 | 32`. Default: `12`.
- `vertical` (optional) accepts `boolean`. Default: `false`.
- `wrap` (optional) accepts `boolean`. Default: `true`.
- `align` (optional) accepts `"center" | "start" | "end" | "stretch" | "baseline"`. Default: `'center'`.
- `justify` (optional) accepts `"start" | "center" | "end" | "space-between"`. Default: `'start'`.
- `className` (optional) accepts `string`. Default: `''`.

## Check Flex locally

Storybook IDs: `focus-flex--default`, `focus-flex--alternative`.

```sh
npx --no-install dsh-focus show Flex --json
npx --no-install dsh-focus show focus-flex--default --json
```
