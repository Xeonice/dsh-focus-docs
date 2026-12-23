# dsh Focus 2.3.0 / Popover

Use `Popover` from `@dsh/focus` with React 19. Show contextual information near a trigger.

## Popover example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Popover } from '@dsh/focus'

export function PopoverExample() {
  return (
    <Popover label="说明" title="来源">
      汇总当前范围内的数据。
    </Popover>
  )
}
```

## Public Popover properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `title` (required) accepts `string`.
- `children` (required) accepts `ReactNode`.

## Check Popover locally

Storybook IDs: `focus-popover--default`, `focus-popover--alternative`.

```sh
npx --no-install dsh-focus show Popover --json
npx --no-install dsh-focus show focus-popover--default --json
```
