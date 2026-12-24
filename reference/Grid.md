# Kijun 3.0.1 / Grid

Use `Grid` from `@douglas-agent/kijun` with React 19. Arrange related content in responsive columns.

## Grid example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Grid } from '@douglas-agent/kijun'

export function GridExample() {
  return (
    <Grid>
      <span>摘要</span>
      <span>记录</span>
    </Grid>
  )
}
```

## Public Grid properties in 3.0.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `columns` (optional) accepts `number`. Default: `3`.
- `minWidth` (optional) accepts `number`. Default: `120`.
- `gap` (optional) accepts `0 | 4 | 8 | 12 | 16 | 20 | 24 | 32`. Default: `12`.

## Check Grid locally

Storybook IDs: `kijun-grid--default`, `kijun-grid--alternative`.

```sh
npx --no-install kijun show Grid --json
npx --no-install kijun show kijun-grid--default --json
```
