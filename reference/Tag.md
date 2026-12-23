# dsh Focus 2.3.0 / Tag

Use `Tag` from `@dsh/focus` with React 19. Show a compact category or attribute.

## Tag example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Tag } from '@dsh/focus'

export function TagExample() {
  return <Tag>草稿</Tag>
}
```

## Public Tag properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `className` (optional) accepts `string`. Default: `''`.
- `tone` (optional) accepts `"neutral" | "danger"`. Default: `'neutral'`.
- `children` (required) accepts `ReactNode`.
- `onRemove` (optional) accepts `() => void`.
- `removeLabel` (optional) accepts `string`.
- `outlined` (optional) accepts `boolean`. Default: `false`.

## Check Tag locally

Storybook IDs: `focus-tag--default`, `focus-tag--alternative`.

```sh
npx --no-install dsh-focus show Tag --json
npx --no-install dsh-focus show focus-tag--default --json
```
