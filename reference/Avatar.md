# Kijun 3.4.0 / Avatar

Use `Avatar` from `@douglas-agent/kijun` with React 19. Represent a named person or account.

## Avatar example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Avatar } from '@douglas-agent/kijun'

export function AvatarExample() {
  return <Avatar name="示例" />
}
```

## Public Avatar properties in 3.4.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `initials` (optional) accepts `string`.
- `name` (required) accepts `string`.
- `src` (optional) accepts `string`.
- `size` (optional) accepts `24 | 32 | 40 | 48`. Default: `32`.
- `square` (optional) accepts `boolean`. Default: `false`.

## Check Avatar locally

Storybook IDs: `kijun-avatar--default`, `kijun-avatar--alternative`.

```sh
npx --no-install kijun show Avatar --json
npx --no-install kijun show kijun-avatar--default --json
```
