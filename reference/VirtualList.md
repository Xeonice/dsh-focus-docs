# dsh Focus 2.3.1 / VirtualList

Use `VirtualList` from `@dsh/focus` with React 19. Render a window of a large collection.

## VirtualList example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { VirtualList } from '@dsh/focus'

export function VirtualListExample() {
  return (
    <VirtualList
      label="日志"
      items={Array.from({ length: 500 }, (_, i) => ({ id: String(i), text: '记录 ' + i }))}
    />
  )
}
```

## Public VirtualList properties in 2.3.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `items` (required) accepts `readonly { id: string; text: string; }[]`.
- `height` (optional) accepts `number`. Default: `240`.
- `rowHeight` (optional) accepts `number`. Default: `36`.
- `overscan` (optional) accepts `number`. Default: `4`.

## Check VirtualList locally

Storybook IDs: `focus-virtuallist--default`, `focus-virtuallist--alternative`.

```sh
npx --no-install dsh-focus show VirtualList --json
npx --no-install dsh-focus show focus-virtuallist--default --json
```
