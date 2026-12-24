# Kijun 3.0.1 / Badge

Use `Badge` from `@douglas-agent/kijun` with React 19. Display a count with an accessible description.

## Badge example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Badge } from '@douglas-agent/kijun'

export function BadgeExample() {
  return <Badge label="待处理" count={2} />
}
```

## Public Badge properties in 3.0.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `subtle` (optional) accepts `boolean`.
- `label` (required) accepts `string`.
- `count` (required) accepts `number`.
- `limit` (optional) accepts `number`. Default: `99`.
- `showZero` (optional) accepts `boolean`. Default: `false`.
- `children` (optional) accepts `ReactNode`.

## Check Badge locally

Storybook IDs: `kijun-badge--default`, `kijun-badge--alternative`.

```sh
npx --no-install kijun show Badge --json
npx --no-install kijun show kijun-badge--default --json
```
