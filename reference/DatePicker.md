# Kijun 3.5.0 / DatePicker

Use `DatePicker` from `@douglas-agent/kijun` with React 19. Select a date with the system picker. Show the time zone beside it.

## DatePicker example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { DatePicker } from '@douglas-agent/kijun'

export function DatePickerExample() {
  return <DatePicker label="开始日期" />
}
```

## Public DatePicker properties in 3.5.0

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

## Check DatePicker locally

Storybook IDs: `kijun-datepicker--default`, `kijun-datepicker--alternative`.

```sh
npx --no-install kijun show DatePicker --json
npx --no-install kijun show kijun-datepicker--default --json
```
