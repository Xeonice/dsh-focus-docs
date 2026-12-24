# Kijun 3.1.0 / Spin

Use `Spin` from `@douglas-agent/kijun` with React 19. Announce ongoing work without a known completion percentage.

## Spin example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Spin } from '@douglas-agent/kijun'

export function SpinExample() {
  return <Spin label="正在加载" />
}
```

## Public Spin properties in 3.1.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `active` (optional) accepts `boolean`. Default: `true`.
- `children` (optional) accepts `ReactNode`.

## Check Spin locally

Storybook IDs: `kijun-spin--default`, `kijun-spin--alternative`.

```sh
npx --no-install kijun show Spin --json
npx --no-install kijun show kijun-spin--default --json
```
