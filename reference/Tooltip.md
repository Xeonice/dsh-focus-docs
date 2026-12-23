# Kijun 3.0.0 / Tooltip

Use `Tooltip` from `@douglas-agent/kijun` with React 19. Explain a control with supplementary text.

## Tooltip example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Tooltip } from '@douglas-agent/kijun'

export function TooltipExample() {
  return <Tooltip label="帮助" content="显示当前范围" />
}
```

## Public Tooltip properties in 3.0.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (optional) accepts `(id: string) => ReactNode`.
- `label` (required) accepts `string`.
- `content` (required) accepts `string`.

## Check Tooltip locally

Storybook IDs: `kijun-tooltip--default`, `kijun-tooltip--alternative`.

```sh
npx --no-install kijun show Tooltip --json
npx --no-install kijun show kijun-tooltip--default --json
```
