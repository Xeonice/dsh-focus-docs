# Kijun 3.0.0 / EmptyState

Use `EmptyState` from `@douglas-agent/kijun` with React 19. Explain why a view is empty and offer a useful next step.

## EmptyState example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { EmptyState } from '@douglas-agent/kijun'

export function EmptyStateExample() {
  return <EmptyState title="没有匹配的记录" />
}
```

## Public EmptyState properties in 3.0.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `title` (required) accepts `string`.
- `children` (optional) accepts `ReactNode`.
- `action` (optional) accepts `ReactNode`.
- `icon` (optional) accepts `ReactNode`.

## Check EmptyState locally

Storybook IDs: `kijun-emptystate--default`, `kijun-emptystate--filtered`, `kijun-emptystate--restricted`, `kijun-emptystate--missing`.

```sh
npx --no-install kijun show EmptyState --json
npx --no-install kijun show kijun-emptystate--default --json
```
