# Kijun 3.0.0 / Image

Use `Image` from `@douglas-agent/kijun` with React 19. Render an image with alternative text.

## Image example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Image } from '@douglas-agent/kijun'

export function ImageExample() {
  return <Image src="/diagram.svg" alt="从待审核到已完成的流程图" />
}
```

## Public Image properties in 3.0.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `src` (required) accepts `string`.
- `alt` (required) accepts `string`.
- `width` (optional) accepts `number`. Default: `360`.
- `preview` (optional) accepts `boolean`. Default: `true`.
- `caption` (optional) accepts `string`.

## Check Image locally

Storybook IDs: `kijun-image--default`, `kijun-image--alternative`.

```sh
npx --no-install kijun show Image --json
npx --no-install kijun show kijun-image--default --json
```
