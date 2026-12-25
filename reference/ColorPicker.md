# Kijun 3.5.0 / ColorPicker

Use `ColorPicker` from `@douglas-agent/kijun` with React 19. Collect a user-selected color value as data.

## ColorPicker example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { ColorPicker } from '@douglas-agent/kijun'

export function ColorPickerExample() {
  return <ColorPicker label="图表颜色" />
}
```

## Public ColorPicker properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `name` (optional) accepts `string`.
- `disabled` (optional) accepts `boolean`.
- `value` (optional) accepts `string`.
- `defaultValue` (optional) accepts `string`. Default: `'#737373'`.
- `onChange` (optional) accepts `(value: string) => void`.

## Check ColorPicker locally

Storybook IDs: `kijun-colorpicker--default`, `kijun-colorpicker--alternative`.

```sh
npx --no-install kijun show ColorPicker --json
npx --no-install kijun show kijun-colorpicker--default --json
```
