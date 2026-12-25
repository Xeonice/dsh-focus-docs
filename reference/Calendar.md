# Kijun 3.5.0 / Calendar

Use `Calendar` from `@douglas-agent/kijun` with React 19. Browse dates in a calendar view.

## Calendar example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Calendar } from '@douglas-agent/kijun'

export function CalendarExample() {
  return <Calendar label="选择日期" />
}
```

## Public Calendar properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `value` (optional) accepts `string`.
- `defaultValue` (optional) accepts `string`. Default: `localToday()`.
- `onChange` (optional) accepts `(date: string) => void`.
- `marked` (optional) accepts `readonly string[]`. Default: `[]`.

## Check Calendar locally

Storybook IDs: `kijun-calendar--default`, `kijun-calendar--alternative`.

```sh
npx --no-install kijun show Calendar --json
npx --no-install kijun show kijun-calendar--default --json
```
