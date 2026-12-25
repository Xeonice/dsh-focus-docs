# Kijun 3.5.0 / Carousel

Use `Carousel` from `@douglas-agent/kijun` with React 19. Move between related slides.

## Carousel example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Carousel } from '@douglas-agent/kijun'

export function CarouselExample() {
  return <Carousel label="说明" items={['第一步', '第二步']} />
}
```

## Public Carousel properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `items` (required) accepts `readonly ReactNode[]`.
- `index` (optional) accepts `number`.
- `defaultIndex` (optional) accepts `number`. Default: `0`.
- `onChange` (optional) accepts `(index: number) => void`.

## Check Carousel locally

Storybook IDs: `kijun-carousel--default`, `kijun-carousel--alternative`.

```sh
npx --no-install kijun show Carousel --json
npx --no-install kijun show kijun-carousel--default --json
```
