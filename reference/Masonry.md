# Kijun 3.4.0 / Masonry

Use `Masonry` from `@douglas-agent/kijun` with React 19. Display items of uneven heights.

## Masonry example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Masonry } from '@douglas-agent/kijun'

export function MasonryExample() {
  return <Masonry items={['短内容', '用于展示自然高度的另一段内容']} />
}
```

## Public Masonry properties in 3.4.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `items` (required) accepts `readonly ReactNode[]`.
- `columns` (optional) accepts `number`. Default: `3`.
- `minWidth` (optional) accepts `number`. Default: `160`.
- `gap` (optional) accepts `0 | 4 | 8 | 12 | 16 | 20 | 24 | 32`. Default: `12`.

## Check Masonry locally

Storybook IDs: `kijun-masonry--default`, `kijun-masonry--alternative`.

```sh
npx --no-install kijun show Masonry --json
npx --no-install kijun show kijun-masonry--default --json
```
