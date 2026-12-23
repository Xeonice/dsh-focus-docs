# dsh Focus 2.3.3 / Notice

Use `Notice` from `@dsh/focus` with React 19. Explain the impact of an event near the affected content.

## Notice example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Notice } from '@dsh/focus'

export function NoticeExample() {
  return <Notice title="草稿已保存">可稍后继续编辑。</Notice>
}
```

## Public Notice properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `className` (optional) accepts `string`.
- `tone` (optional) accepts `"info" | "warning" | "error" | "success"`. Default: `'info'`.
- `title` (optional) accepts `string`.
- `children` (optional) accepts `ReactNode`.
- `action` (optional) accepts `ReactNode`.
- `live` (optional) accepts `"off" | "polite" | "assertive"`. Default: `'off'`.

## Check Notice locally

Storybook IDs: `focus-notice--default`, `focus-notice--warning`, `focus-notice--success`, `focus-notice--error`.

```sh
npx --no-install dsh-focus show Notice --json
npx --no-install dsh-focus show focus-notice--default --json
```
