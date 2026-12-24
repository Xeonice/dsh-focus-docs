# Kijun 3.0.1 / Divider

Use `Divider` from `@douglas-agent/kijun` with React 19. Separate adjacent content groups.

## Divider example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Divider } from '@douglas-agent/kijun'

export function DividerExample() {
  return <Divider />
}
```

## Public Divider properties in 3.0.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (optional) accepts `ReactNode`.
- `vertical` (optional) accepts `boolean`. Default: `false`.
- `dashed` (optional) accepts `boolean`. Default: `false`.

## Check Divider locally

Storybook IDs: `kijun-divider--default`, `kijun-divider--alternative`.

```sh
npx --no-install kijun show Divider --json
npx --no-install kijun show kijun-divider--default --json
```
