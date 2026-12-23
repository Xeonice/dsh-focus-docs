# dsh Focus 2.3.0 / Grid

Use `Grid` from `@dsh/focus` with React 19. Arrange related content in responsive columns.

## Grid example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Grid } from '@dsh/focus'

export function GridExample() {
  return (
    <Grid>
      <span>摘要</span>
      <span>记录</span>
    </Grid>
  )
}
```

## Public Grid properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `columns` (optional) accepts `number`. Default: `3`.
- `minWidth` (optional) accepts `number`. Default: `120`.
- `gap` (optional) accepts `0 | 4 | 8 | 12 | 16 | 20 | 24 | 32`. Default: `12`.

## Check Grid locally

Storybook IDs: `focus-grid--default`, `focus-grid--alternative`.

```sh
npx --no-install dsh-focus show Grid --json
npx --no-install dsh-focus show focus-grid--default --json
```
