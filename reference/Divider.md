# dsh Focus 2.3.0 / Divider

Use `Divider` from `@dsh/focus` with React 19. Separate adjacent content groups.

## Divider example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Divider } from '@dsh/focus'

export function DividerExample() {
  return <Divider />
}
```

## Public Divider properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (optional) accepts `ReactNode`.
- `vertical` (optional) accepts `boolean`. Default: `false`.
- `dashed` (optional) accepts `boolean`. Default: `false`.

## Check Divider locally

Storybook IDs: `focus-divider--default`, `focus-divider--alternative`.

```sh
npx --no-install dsh-focus show Divider --json
npx --no-install dsh-focus show focus-divider--default --json
```
