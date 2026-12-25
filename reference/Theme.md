# Kijun 3.4.0 / Theme

Use `Theme` from `@douglas-agent/kijun` with React 19. Apply light or dark mode to a component tree.

## Theme example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Theme, Button } from '@douglas-agent/kijun'
import '@douglas-agent/kijun/kijun.css'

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

## Public Theme properties in 3.4.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (optional) accepts `ReactNode`.
- `mode` (required) accepts `"light" | "dark"`.

## Check Theme locally

Storybook IDs: `kijun-theme--default`, `kijun-theme--pair`.

```sh
npx --no-install kijun show Theme --json
npx --no-install kijun show kijun-theme--default --json
```
