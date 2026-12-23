# dsh Focus 2.3.0 / DshMark

Use `DshMark` from `@dsh/focus` with React 19. Render the shared workspace mark.

## DshMark example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { DshMark } from '@dsh/focus'

export function DshMarkExample() {
  return <DshMark />
}
```

## Public DshMark properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `color` (optional) accepts `string`.
- `height` (optional) accepts `string | number | undefined`.
- `width` (optional) accepts `string | number | undefined`.
- `label` (optional) accepts `string`.

## Check DshMark locally

Storybook IDs: `focus-dshmark--default`, `focus-dshmark--lockup`, `focus-dshmark--inverse`.

```sh
npx --no-install dsh-focus show DshMark --json
npx --no-install dsh-focus show focus-dshmark--default --json
```
