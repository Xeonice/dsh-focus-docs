# dsh Focus 2.3.1 / Button

Use `Button` from `@dsh/focus` with React 19. Trigger a primary, secondary, quiet or dangerous action. Disable duplicate submissions during loading.

## Button example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Button } from '@dsh/focus'

export function SaveAction({ saving, save }: { saving: boolean; save: () => void }) {
  return (
    <Button variant="primary" loading={saving} disabled={saving} onClick={save}>
      保存
    </Button>
  )
}
```

## Public Button properties in 2.3.1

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

Storybook IDs: `focus-button--default`, `focus-button--secondary`, `focus-button--quiet`, `focus-button--danger`, `focus-button--loading`, `focus-button--disabled`, `focus-button--hierarchy`.

```sh
npx --no-install dsh-focus show Button --json
npx --no-install dsh-focus show focus-button--default --json
```
