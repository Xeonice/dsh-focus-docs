# dsh Focus 2.3.3 / Image

Use `Image` from `@dsh/focus` with React 19. Render an image with alternative text.

## Image example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Image } from '@dsh/focus'

export function ImageExample() {
  return <Image src="/diagram.svg" alt="从待审核到已完成的流程图" />
}
```

## Public Image properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `src` (required) accepts `string`.
- `alt` (required) accepts `string`.
- `width` (optional) accepts `number`. Default: `360`.
- `preview` (optional) accepts `boolean`. Default: `true`.
- `caption` (optional) accepts `string`.

## Check Image locally

Storybook IDs: `focus-image--default`, `focus-image--alternative`.

```sh
npx --no-install dsh-focus show Image --json
npx --no-install dsh-focus show focus-image--default --json
```
