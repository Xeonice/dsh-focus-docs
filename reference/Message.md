# dsh Focus 2.3.3 / Message

Use `Message` from `@dsh/focus` with React 19. Give immediate feedback about a short action.

## Message example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Message } from '@dsh/focus'

export function MessageExample() {
  return <Message>已复制</Message>
}
```

## Public Message properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `tone` (optional) accepts `"info" | "success" | "warning" | "error"`. Default: `'info'`.
- `floating` (optional) accepts `boolean`. Default: `false`.
- `className` (optional) accepts `string`. Default: `''`.

## Check Message locally

Storybook IDs: `focus-message--default`, `focus-message--alternative`.

```sh
npx --no-install dsh-focus show Message --json
npx --no-install dsh-focus show focus-message--default --json
```
