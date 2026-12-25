# Kijun 3.4.0 / Message

Use `Message` from `@douglas-agent/kijun` with React 19. Give immediate feedback about a short action.

## Message example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Message } from '@douglas-agent/kijun'

export function MessageExample() {
  return <Message>已复制</Message>
}
```

## Public Message properties in 3.4.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `tone` (optional) accepts `"info" | "success" | "warning" | "error"`. Default: `'info'`.
- `floating` (optional) accepts `boolean`. Default: `false`.
- `className` (optional) accepts `string`. Default: `''`.

## Check Message locally

Storybook IDs: `kijun-message--default`, `kijun-message--alternative`.

```sh
npx --no-install kijun show Message --json
npx --no-install kijun show kijun-message--default --json
```
