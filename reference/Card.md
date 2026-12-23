# dsh Focus 2.3.0 / Card

Use `Card` from `@dsh/focus` with React 19. Group related information in one surface.

## Card example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Card } from '@dsh/focus'

export function CardExample() {
  return <Card>当前范围的摘要</Card>
}
```

## Public Card properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `className` (optional) accepts `string`. Default: `''`.
- `headingLevel` (optional) accepts `2 | 3`.
- `title` (optional) accepts `ReactNode`.
- `extra` (optional) accepts `ReactNode`.
- `children` (required) accepts `ReactNode`.
- `footer` (optional) accepts `ReactNode`.
- `compact` (optional) accepts `boolean`. Default: `false`.

## Check Card locally

Storybook IDs: `focus-card--default`, `focus-card--alternative`.

```sh
npx --no-install dsh-focus show Card --json
npx --no-install dsh-focus show focus-card--default --json
```
