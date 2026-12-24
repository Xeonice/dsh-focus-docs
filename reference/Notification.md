# Kijun 3.0.1 / Notification

Use `Notification` from `@douglas-agent/kijun` with React 19. Describe an event that may require further attention.

## Notification example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Notification } from '@douglas-agent/kijun'

export function NotificationExample() {
  return <Notification title="导出完成">可下载文件。</Notification>
}
```

## Public Notification properties in 3.0.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `title` (required) accepts `string`.
- `children` (required) accepts `ReactNode`.
- `tone` (optional) accepts `"info" | "success" | "warning" | "error"`. Default: `'info'`.
- `action` (optional) accepts `ReactNode`.
- `onClose` (optional) accepts `() => void`.
- `floating` (optional) accepts `boolean`. Default: `false`.

## Check Notification locally

Storybook IDs: `kijun-notification--default`, `kijun-notification--alternative`.

```sh
npx --no-install kijun show Notification --json
npx --no-install kijun show kijun-notification--default --json
```
