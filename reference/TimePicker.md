# Kijun 3.5.0 / TimePicker

Use `TimePicker` from `@douglas-agent/kijun` with React 19. Select a time of day with the system picker. Show the time zone beside it.

## TimePicker example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { TimePicker } from '@douglas-agent/kijun'

export function TimePickerExample() {
  return <TimePicker label="开始时间" />
}
```

## Public TimePicker properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `name` (optional) accepts `string`.
- `disabled` (optional) accepts `boolean`.
- `required` (optional) accepts `boolean`.
- `hint` (optional) accepts `string`.
- `error` (optional) accepts `string`.
- `value` (optional) accepts `string`.
- `defaultValue` (optional) accepts `string`.
- `onChange` (optional) accepts `(value: string) => void`.
- `min` (optional) accepts `string`.
- `max` (optional) accepts `string`.
- `step` (optional) accepts `number`.

## Check TimePicker locally

Storybook IDs: `kijun-timepicker--default`, `kijun-timepicker--alternative`.

```sh
npx --no-install kijun show TimePicker --json
npx --no-install kijun show kijun-timepicker--default --json
```
