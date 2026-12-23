# dsh Focus 2.3.0 / Link

Use `Link` from `@dsh/focus` with React 19. Navigate to a URL while preserving native link behavior.

## Link example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Link } from '@dsh/focus'

export function LinkExample() {
  return <Link href="#history">查看记录</Link>
}
```

## Public Link properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `href` (required) accepts `string`.
- `variant` (optional) accepts `"text" | "inline" | "block" | "primary" | "secondary" | "quiet"`. Default: `'text'`.
- `size` (optional) accepts `"md" | "sm"`. Default: `'md'`.
- `ref` (optional) accepts `Ref<HTMLAnchorElement> | undefined`.

## Check Link locally

Storybook IDs: `focus-link--default`, `focus-link--primary`.

```sh
npx --no-install dsh-focus show Link --json
npx --no-install dsh-focus show focus-link--default --json
```
