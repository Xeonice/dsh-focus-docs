# dsh Focus 2.3.0 / Calendar

Use `Calendar` from `@dsh/focus` with React 19. Browse dates in a calendar view.

## Calendar example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Calendar } from '@dsh/focus'

export function CalendarExample() {
  return <Calendar label="选择日期" />
}
```

## Public Calendar properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `value` (optional) accepts `string`.
- `defaultValue` (optional) accepts `string`. Default: `localToday()`.
- `onChange` (optional) accepts `(date: string) => void`.
- `marked` (optional) accepts `readonly string[]`. Default: `[]`.

## Check Calendar locally

Storybook IDs: `focus-calendar--default`, `focus-calendar--alternative`.

```sh
npx --no-install dsh-focus show Calendar --json
npx --no-install dsh-focus show focus-calendar--default --json
```
