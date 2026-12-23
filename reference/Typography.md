# dsh Focus 2.3.1 / Typography

Use `Typography` from `@dsh/focus` with React 19. Set the hierarchy for titles, body content and supporting text.

## Typography example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Typography } from '@dsh/focus'

export function TypographyExample() {
  return <Typography>项目摘要</Typography>
}
```

## Public Typography properties in 2.3.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `as` (optional) accepts `"h1" | "h2" | "h3" | "h4" | "p" | "span" | "code" | "a"`. Default: `'p'`.
- `tone` (optional) accepts `"primary" | "secondary"`. Default: `'primary'`.
- `children` (required) accepts `ReactNode`.
- `href` (optional) accepts `string`.
- `className` (optional) accepts `string`. Default: `''`.
- `id` (optional) accepts `string`.
- `target` (optional) accepts `"_blank" | "_self" | "_top"`.
- `action` (optional) accepts `boolean`. Default: `false`.

## Check Typography locally

Storybook IDs: `focus-typography--default`, `focus-typography--alternative`.

```sh
npx --no-install dsh-focus show Typography --json
npx --no-install dsh-focus show focus-typography--default --json
```
