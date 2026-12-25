# Kijun 3.4.0 / Slider

Use `Slider` from `@douglas-agent/kijun` with React 19. Adjust a numeric value along a range.

## Slider example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Slider } from '@douglas-agent/kijun'

export function SliderExample() {
  return <Slider label="缩放" />
}
```

## Public Slider properties in 3.4.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `name` (optional) accepts `string`.
- `disabled` (optional) accepts `boolean`.
- `value` (optional) accepts `number`.
- `defaultValue` (optional) accepts `number`.
- `onChange` (optional) accepts `(value: number) => void`.
- `min` (optional) accepts `number`. Default: `0`.
- `max` (optional) accepts `number`. Default: `100`.
- `step` (optional) accepts `number`. Default: `1`.
- `trackOnly` (optional) accepts `boolean`. Default: `false`.
- `suffix` (optional) accepts `string`. Default: `''`.

## Check Slider locally

Storybook IDs: `kijun-slider--default`, `kijun-slider--alternative`.

```sh
npx --no-install kijun show Slider --json
npx --no-install kijun show kijun-slider--default --json
```
