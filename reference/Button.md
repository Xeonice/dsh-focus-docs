# Kijun 3.1.0 / Button

Use `Button` from `@douglas-agent/kijun` with React 19. Trigger a primary, secondary, quiet or dangerous action. Disable duplicate submissions during loading. Declare aria-haspopup="dialog" on a dialog opener to restore focus after a pointer click even in WebKit.

## Button example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Button } from '@douglas-agent/kijun'

export function SaveAction({ saving, save }: { saving: boolean; save: () => void }) {
  return (
    <Button variant="primary" loading={saving} disabled={saving} onClick={save}>
      保存
    </Button>
  )
}
```

## Public Button properties in 3.1.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `onClick` (optional) accepts `MouseEventHandler<HTMLButtonElement>`.
- `disabled` (optional) accepts `boolean`.
- `type` (optional) accepts `"submit" | "reset" | "button"`. Default: `'button'`.
- `ref` (optional) accepts `Ref<HTMLButtonElement> | undefined`.
- `variant` (optional) accepts `"primary" | "secondary" | "quiet" | "danger"`. Default: `'secondary'`.
- `size` (optional) accepts `"sm" | "md"`. Default: `'md'`.
- `loading` (optional) accepts `boolean`.

## Check Button locally

Storybook IDs: `kijun-button--default`, `kijun-button--secondary`, `kijun-button--quiet`, `kijun-button--danger`, `kijun-button--loading`, `kijun-button--disabled`, `kijun-button--hierarchy`.

```sh
npx --no-install kijun show Button --json
npx --no-install kijun show kijun-button--default --json
```
