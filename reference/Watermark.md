# dsh Focus 2.3.2 / Watermark

Use `Watermark` from `@dsh/focus` with React 19. Mark a preview with attribution or ownership text.

## Watermark example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Watermark } from '@dsh/focus'

export function WatermarkExample() {
  return <Watermark text="预览">示例内容</Watermark>
}
```

## Public Watermark properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `text` (required) accepts `string`.
- `children` (required) accepts `ReactNode`.
- `angle` (optional) accepts `number`. Default: `-20`.

## Check Watermark locally

Storybook IDs: `focus-watermark--default`, `focus-watermark--alternative`.

```sh
npx --no-install dsh-focus show Watermark --json
npx --no-install dsh-focus show focus-watermark--default --json
```
