# Kijun 3.4.1 / Card

Use `Card` from `@douglas-agent/kijun` with React 19. Group related information in one surface.

## Card example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Card } from '@douglas-agent/kijun'

export function CardExample() {
  return <Card>当前范围的摘要</Card>
}
```

## Public Card properties in 3.4.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `className` (optional) accepts `string`. Default: `''`.
- `headingLevel` (optional) accepts `2 | 3`.
- `title` (optional) accepts `ReactNode`.
- `extra` (optional) accepts `ReactNode`.
- `children` (required) accepts `ReactNode`.
- `footer` (optional) accepts `ReactNode`.
- `compact` (optional) accepts `boolean`. Default: `false`.

## Check Card locally

Storybook IDs: `kijun-card--default`, `kijun-card--alternative`.

```sh
npx --no-install kijun show Card --json
npx --no-install kijun show kijun-card--default --json
```
