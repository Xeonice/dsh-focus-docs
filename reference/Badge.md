# dsh Focus 2.3.0 / Badge

Use `Badge` from `@dsh/focus` with React 19. Display a count with an accessible description.

## Badge example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Badge } from '@dsh/focus'

export function BadgeExample() {
  return <Badge label="待处理" count={2} />
}
```

## Public Badge properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `subtle` (optional) accepts `boolean`.
- `label` (required) accepts `string`.
- `count` (required) accepts `number`.
- `limit` (optional) accepts `number`. Default: `99`.
- `showZero` (optional) accepts `boolean`. Default: `false`.
- `children` (optional) accepts `ReactNode`.

## Check Badge locally

Storybook IDs: `focus-badge--default`, `focus-badge--alternative`.

```sh
npx --no-install dsh-focus show Badge --json
npx --no-install dsh-focus show focus-badge--default --json
```
