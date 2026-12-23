# dsh Focus 2.3.2 / Notification

Use `Notification` from `@dsh/focus` with React 19. Describe an event that may require further attention.

## Notification example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Notification } from '@dsh/focus'

export function NotificationExample() {
  return <Notification title="导出完成">可下载文件。</Notification>
}
```

## Public Notification properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `title` (required) accepts `string`.
- `children` (required) accepts `ReactNode`.
- `tone` (optional) accepts `"info" | "success" | "warning" | "error"`. Default: `'info'`.
- `action` (optional) accepts `ReactNode`.
- `onClose` (optional) accepts `() => void`.
- `floating` (optional) accepts `boolean`. Default: `false`.

## Check Notification locally

Storybook IDs: `focus-notification--default`, `focus-notification--alternative`.

```sh
npx --no-install dsh-focus show Notification --json
npx --no-install dsh-focus show focus-notification--default --json
```
