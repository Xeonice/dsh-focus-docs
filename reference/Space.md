# Kijun 3.2.0 / Space

Use `Space` from `@douglas-agent/kijun` with React 19. Apply consistent spacing between related elements.

## Space example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Space } from '@douglas-agent/kijun'

export function SpaceExample() {
  return (
    <Space>
      <span>一</span>
      <span>二</span>
    </Space>
  )
}
```

## Public Space properties in 3.2.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `gap` (optional) accepts `0 | 4 | 8 | 12 | 16 | 20 | 24 | 32`. Default: `8`.
- `vertical` (optional) accepts `boolean`. Default: `false`.
- `className` (optional) accepts `string`.

## Check Space locally

Storybook IDs: `kijun-space--default`, `kijun-space--alternative`.

```sh
npx --no-install kijun show Space --json
npx --no-install kijun show kijun-space--default --json
```
