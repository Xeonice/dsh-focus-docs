# dsh Focus 2.3.2 / Spin

Use `Spin` from `@dsh/focus` with React 19. Announce ongoing work without a known completion percentage.

## Spin example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Spin } from '@dsh/focus'

export function SpinExample() {
  return <Spin label="正在加载" />
}
```

## Public Spin properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `active` (optional) accepts `boolean`. Default: `true`.
- `children` (optional) accepts `ReactNode`.

## Check Spin locally

Storybook IDs: `focus-spin--default`, `focus-spin--alternative`.

```sh
npx --no-install dsh-focus show Spin --json
npx --no-install dsh-focus show focus-spin--default --json
```
