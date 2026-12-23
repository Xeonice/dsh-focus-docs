# dsh Focus 2.3.0 / Theme

Use `Theme` from `@dsh/focus` with React 19. Apply light or dark mode to a component tree.

## Theme example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Theme, Button } from '@dsh/focus'
import '@dsh/focus/focus.css'

export function ThemedApp({
  mode,
  inspect,
}: {
  mode: 'light' | 'dark'
  inspect: () => void
}) {
  return (
    <Theme mode={mode}>
      <Button onClick={inspect}>查看详情</Button>
    </Theme>
  )
}
```

## Public Theme properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (optional) accepts `ReactNode`.
- `mode` (required) accepts `"light" | "dark"`.

## Check Theme locally

Storybook IDs: `focus-theme--default`, `focus-theme--pair`.

```sh
npx --no-install dsh-focus show Theme --json
npx --no-install dsh-focus show focus-theme--default --json
```
