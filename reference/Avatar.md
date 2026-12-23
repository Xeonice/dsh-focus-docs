# dsh Focus 2.3.2 / Avatar

Use `Avatar` from `@dsh/focus` with React 19. Represent a named person or account.

## Avatar example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Avatar } from '@dsh/focus'

export function AvatarExample() {
  return <Avatar name="示例" />
}
```

## Public Avatar properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `initials` (optional) accepts `string`.
- `name` (required) accepts `string`.
- `src` (optional) accepts `string`.
- `size` (optional) accepts `24 | 32 | 40 | 48`. Default: `32`.
- `square` (optional) accepts `boolean`. Default: `false`.

## Check Avatar locally

Storybook IDs: `focus-avatar--default`, `focus-avatar--alternative`.

```sh
npx --no-install dsh-focus show Avatar --json
npx --no-install dsh-focus show focus-avatar--default --json
```
