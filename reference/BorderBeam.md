# dsh Focus 2.3.0 / BorderBeam

Use `BorderBeam` from `@dsh/focus` with React 19. Briefly highlight changed content.

## BorderBeam example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { BorderBeam } from '@dsh/focus'

export function BorderBeamExample() {
  return <BorderBeam>内容已更新</BorderBeam>
}
```

## Public BorderBeam properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `active` (optional) accepts `boolean`. Default: `true`.

## Check BorderBeam locally

Storybook IDs: `focus-borderbeam--default`, `focus-borderbeam--alternative`.

```sh
npx --no-install dsh-focus show BorderBeam --json
npx --no-install dsh-focus show focus-borderbeam--default --json
```
