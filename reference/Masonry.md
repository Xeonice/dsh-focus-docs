# dsh Focus 2.3.3 / Masonry

Use `Masonry` from `@dsh/focus` with React 19. Display items of uneven heights.

## Masonry example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Masonry } from '@dsh/focus'

export function MasonryExample() {
  return <Masonry items={['短内容', '用于展示自然高度的另一段内容']} />
}
```

## Public Masonry properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `items` (required) accepts `readonly ReactNode[]`.
- `columns` (optional) accepts `number`. Default: `3`.
- `minWidth` (optional) accepts `number`. Default: `160`.
- `gap` (optional) accepts `0 | 4 | 8 | 12 | 16 | 20 | 24 | 32`. Default: `12`.

## Check Masonry locally

Storybook IDs: `focus-masonry--default`, `focus-masonry--alternative`.

```sh
npx --no-install dsh-focus show Masonry --json
npx --no-install dsh-focus show focus-masonry--default --json
```
