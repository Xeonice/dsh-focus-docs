# dsh Focus 2.3.3 / Progress

Use `Progress` from `@dsh/focus` with React 19. Show a known completion value.

## Progress example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Progress } from '@dsh/focus'

export function ProgressExample() {
  return <Progress label="已完成" value={64} />
}
```

## Public Progress properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `value` (required) accepts `number`.
- `max` (optional) accepts `number`. Default: `100`.
- `showText` (optional) accepts `boolean`. Default: `true`.

## Check Progress locally

Storybook IDs: `focus-progress--default`, `focus-progress--alternative`.

```sh
npx --no-install dsh-focus show Progress --json
npx --no-install dsh-focus show focus-progress--default --json
```
