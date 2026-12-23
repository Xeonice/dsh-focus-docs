# dsh Focus 2.3.3 / Space

Use `Space` from `@dsh/focus` with React 19. Apply consistent spacing between related elements.

## Space example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Space } from '@dsh/focus'

export function SpaceExample() {
  return (
    <Space>
      <span>一</span>
      <span>二</span>
    </Space>
  )
}
```

## Public Space properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `gap` (optional) accepts `0 | 4 | 8 | 12 | 16 | 20 | 24 | 32`. Default: `8`.
- `vertical` (optional) accepts `boolean`. Default: `false`.
- `className` (optional) accepts `string`.

## Check Space locally

Storybook IDs: `focus-space--default`, `focus-space--alternative`.

```sh
npx --no-install dsh-focus show Space --json
npx --no-install dsh-focus show focus-space--default --json
```
