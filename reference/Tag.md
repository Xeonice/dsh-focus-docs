# Kijun 3.1.0 / Tag

Use `Tag` from `@douglas-agent/kijun` with React 19. Show a compact category or attribute.

## Tag example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Tag } from '@douglas-agent/kijun'

export function TagExample() {
  return <Tag>草稿</Tag>
}
```

## Public Tag properties in 3.1.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `className` (optional) accepts `string`. Default: `''`.
- `tone` (optional) accepts `"neutral" | "danger"`. Default: `'neutral'`.
- `children` (required) accepts `ReactNode`.
- `onRemove` (optional) accepts `() => void`.
- `removeLabel` (optional) accepts `string`.
- `outlined` (optional) accepts `boolean`. Default: `false`.

## Check Tag locally

Storybook IDs: `kijun-tag--default`, `kijun-tag--alternative`.

```sh
npx --no-install kijun show Tag --json
npx --no-install kijun show kijun-tag--default --json
```
