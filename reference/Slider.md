# dsh Focus 2.3.1 / Slider

Use `Slider` from `@dsh/focus` with React 19. Adjust a numeric value along a range.

## Slider example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Slider } from '@dsh/focus'

export function SliderExample() {
  return <Slider label="缩放" />
}
```

## Public Slider properties in 2.3.1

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

Storybook IDs: `focus-slider--default`, `focus-slider--alternative`.

```sh
npx --no-install dsh-focus show Slider --json
npx --no-install dsh-focus show focus-slider--default --json
```
