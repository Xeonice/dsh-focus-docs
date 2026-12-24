# Kijun 3.0.1 / Affix

Use `Affix` from `@douglas-agent/kijun` with React 19. Keep a control visible within a scrolling section.

## Affix example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Affix } from '@douglas-agent/kijun'

export function AffixExample() {
  return <Affix>筛选条件</Affix>
}
```

## Public Affix properties in 3.0.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `edge` (optional) accepts `"top" | "bottom"`. Default: `'top'`.
- `offset` (optional) accepts `number`. Default: `0`.

## Check Affix locally

Storybook IDs: `kijun-affix--default`, `kijun-affix--alternative`.

```sh
npx --no-install kijun show Affix --json
npx --no-install kijun show kijun-affix--default --json
```
