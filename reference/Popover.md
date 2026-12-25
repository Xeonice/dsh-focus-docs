# Kijun 3.4.1 / Popover

Use `Popover` from `@douglas-agent/kijun` with React 19. Show contextual information near a trigger.

## Popover example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Popover } from '@douglas-agent/kijun'

export function PopoverExample() {
  return (
    <Popover label="说明" title="来源">
      汇总当前范围内的数据。
    </Popover>
  )
}
```

## Public Popover properties in 3.4.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `title` (required) accepts `string`.
- `children` (required) accepts `ReactNode`.

## Check Popover locally

Storybook IDs: `kijun-popover--default`, `kijun-popover--alternative`.

```sh
npx --no-install kijun show Popover --json
npx --no-install kijun show kijun-popover--default --json
```
