# dsh Focus 2.3.3 / Carousel

Use `Carousel` from `@dsh/focus` with React 19. Move between related slides.

## Carousel example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Carousel } from '@dsh/focus'

export function CarouselExample() {
  return <Carousel label="说明" items={['第一步', '第二步']} />
}
```

## Public Carousel properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `items` (required) accepts `readonly ReactNode[]`.
- `index` (optional) accepts `number`.
- `defaultIndex` (optional) accepts `number`. Default: `0`.
- `onChange` (optional) accepts `(index: number) => void`.

## Check Carousel locally

Storybook IDs: `focus-carousel--default`, `focus-carousel--alternative`.

```sh
npx --no-install dsh-focus show Carousel --json
npx --no-install dsh-focus show focus-carousel--default --json
```
