# dsh Focus 2.3.2 / Tooltip

Use `Tooltip` from `@dsh/focus` with React 19. Explain a control with supplementary text.

## Tooltip example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Tooltip } from '@dsh/focus'

export function TooltipExample() {
  return <Tooltip label="帮助" content="显示当前范围" />
}
```

## Public Tooltip properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (optional) accepts `(id: string) => ReactNode`.
- `label` (required) accepts `string`.
- `content` (required) accepts `string`.

## Check Tooltip locally

Storybook IDs: `focus-tooltip--default`, `focus-tooltip--alternative`.

```sh
npx --no-install dsh-focus show Tooltip --json
npx --no-install dsh-focus show focus-tooltip--default --json
```
