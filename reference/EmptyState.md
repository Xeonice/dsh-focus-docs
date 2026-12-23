# dsh Focus 2.3.0 / EmptyState

Use `EmptyState` from `@dsh/focus` with React 19. Explain why a view is empty and offer a useful next step.

## EmptyState example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { EmptyState } from '@dsh/focus'

export function EmptyStateExample() {
  return <EmptyState title="没有匹配的记录" />
}
```

## Public EmptyState properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `title` (required) accepts `string`.
- `children` (optional) accepts `ReactNode`.
- `action` (optional) accepts `ReactNode`.
- `icon` (optional) accepts `ReactNode`.

## Check EmptyState locally

Storybook IDs: `focus-emptystate--default`, `focus-emptystate--filtered`, `focus-emptystate--restricted`, `focus-emptystate--missing`.

```sh
npx --no-install dsh-focus show EmptyState --json
npx --no-install dsh-focus show focus-emptystate--default --json
```
