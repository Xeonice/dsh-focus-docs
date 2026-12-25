# Kijun 3.4.1 / Typography

Use `Typography` from `@douglas-agent/kijun` with React 19. Set the hierarchy for titles, body content and supporting text.

## Typography example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Typography } from '@douglas-agent/kijun'

export function TypographyExample() {
  return <Typography>项目摘要</Typography>
}
```

## Public Typography properties in 3.4.1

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

Storybook IDs: `kijun-typography--default`, `kijun-typography--alternative`.

```sh
npx --no-install kijun show Typography --json
npx --no-install kijun show kijun-typography--default --json
```
