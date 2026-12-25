# Kijun 3.5.0 / Watermark

Use `Watermark` from `@douglas-agent/kijun` with React 19. Mark a preview with attribution or ownership text.

## Watermark example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Watermark } from '@douglas-agent/kijun'

export function WatermarkExample() {
  return <Watermark text="预览">示例内容</Watermark>
}
```

## Public Watermark properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `text` (required) accepts `string`.
- `children` (required) accepts `ReactNode`.
- `angle` (optional) accepts `number`. Default: `-20`.

## Check Watermark locally

Storybook IDs: `kijun-watermark--default`, `kijun-watermark--alternative`.

```sh
npx --no-install kijun show Watermark --json
npx --no-install kijun show kijun-watermark--default --json
```
