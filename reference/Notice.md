# Kijun 3.4.1 / Notice

Use `Notice` from `@douglas-agent/kijun` with React 19. Explain the impact of an event near the affected content. Put a related button in action so it can wrap separately from the message.

## Notice example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Notice } from '@douglas-agent/kijun'

export function NoticeExample() {
  return <Notice title="草稿已保存">可稍后继续编辑。</Notice>
}
```

## Public Notice properties in 3.4.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `className` (optional) accepts `string`.
- `tone` (optional) accepts `"info" | "warning" | "error" | "success"`. Default: `'info'`.
- `title` (optional) accepts `string`.
- `children` (optional) accepts `ReactNode`.
- `action` (optional) accepts `ReactNode`.
- `live` (optional) accepts `"off" | "polite" | "assertive"`. Default: `'off'`.

## Check Notice locally

Storybook IDs: `kijun-notice--default`, `kijun-notice--warning`, `kijun-notice--success`, `kijun-notice--error`.

```sh
npx --no-install kijun show Notice --json
npx --no-install kijun show kijun-notice--default --json
```
