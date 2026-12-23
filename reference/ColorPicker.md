# dsh Focus 2.3.2 / ColorPicker

Use `ColorPicker` from `@dsh/focus` with React 19. Collect a user-selected color value as data.

## ColorPicker example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { ColorPicker } from '@dsh/focus'

export function ColorPickerExample() {
  return <ColorPicker label="图表颜色" />
}
```

## Public ColorPicker properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `name` (optional) accepts `string`.
- `disabled` (optional) accepts `boolean`.
- `value` (optional) accepts `string`.
- `defaultValue` (optional) accepts `string`. Default: `'#737373'`.
- `onChange` (optional) accepts `(value: string) => void`.

## Check ColorPicker locally

Storybook IDs: `focus-colorpicker--default`, `focus-colorpicker--alternative`.

```sh
npx --no-install dsh-focus show ColorPicker --json
npx --no-install dsh-focus show focus-colorpicker--default --json
```
