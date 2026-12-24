# Kijun 3.2.0 / Link

Use `Link` from `@douglas-agent/kijun` with React 19. Navigate to a URL while preserving native link behavior.

## Link example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Link } from '@douglas-agent/kijun'

export function LinkExample() {
  return <Link href="#history">查看记录</Link>
}
```

## Public Link properties in 3.2.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `href` (required) accepts `string`.
- `variant` (optional) accepts `"text" | "inline" | "block" | "primary" | "secondary" | "quiet"`. Default: `'text'`.
- `size` (optional) accepts `"md" | "sm"`. Default: `'md'`.
- `ref` (optional) accepts `Ref<HTMLAnchorElement> | undefined`.

## Check Link locally

Storybook IDs: `kijun-link--default`, `kijun-link--primary`.

```sh
npx --no-install kijun show Link --json
npx --no-install kijun show kijun-link--default --json
```
