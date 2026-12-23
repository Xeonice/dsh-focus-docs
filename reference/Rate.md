# dsh Focus 2.3.2 / Rate

Use `Rate` from `@dsh/focus` with React 19. Collect a rating.

## Rate example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Rate } from '@dsh/focus'

export function RateExample() {
  return <Rate label="有用程度" />
}
```

## Public Rate properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `name` (optional) accepts `string`.
- `disabled` (optional) accepts `boolean`.
- `value` (optional) accepts `number`.
- `defaultValue` (optional) accepts `number`. Default: `0`.
- `count` (optional) accepts `number`. Default: `5`.
- `onChange` (optional) accepts `(score: number) => void`.

## Check Rate locally

Storybook IDs: `focus-rate--default`, `focus-rate--alternative`.

```sh
npx --no-install dsh-focus show Rate --json
npx --no-install dsh-focus show focus-rate--default --json
```
