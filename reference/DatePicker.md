# dsh Focus 2.3.1 / DatePicker

Use `DatePicker` from `@dsh/focus` with React 19. Select a date.

## DatePicker example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { DatePicker } from '@dsh/focus'

export function DatePickerExample() {
  return <DatePicker label="开始日期" />
}
```

## Public DatePicker properties in 2.3.1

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

Storybook IDs: `focus-datepicker--default`, `focus-datepicker--alternative`.

```sh
npx --no-install dsh-focus show DatePicker --json
npx --no-install dsh-focus show focus-datepicker--default --json
```
