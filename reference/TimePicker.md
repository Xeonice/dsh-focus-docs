# dsh Focus 2.3.0 / TimePicker

Use `TimePicker` from `@dsh/focus` with React 19. Select a time of day.

## TimePicker example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { TimePicker } from '@dsh/focus'

export function TimePickerExample() {
  return <TimePicker label="开始时间" />
}
```

## Public TimePicker properties in 2.3.0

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

Storybook IDs: `focus-timepicker--default`, `focus-timepicker--alternative`.

```sh
npx --no-install dsh-focus show TimePicker --json
npx --no-install dsh-focus show focus-timepicker--default --json
```
