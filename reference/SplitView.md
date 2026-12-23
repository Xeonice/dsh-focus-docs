# dsh Focus 2.3.2 / SplitView

Use `SplitView` from `@dsh/focus` with React 19. Place a selectable queue beside its detail panel. Connect the queue controls to the panel ID.

## SplitView example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { SplitView } from '@dsh/focus'

export function SplitViewExample() {
  return (
    <SplitView label="详情" queue={<span>列表</span>}>
      选中项的内容
    </SplitView>
  )
}
```

## Public SplitView properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `panelId` (optional) accepts `string`.
- `classNames` (optional) accepts `{ queue?: string | undefined; panel?: string | undefined; }`.
- `queue` (required) accepts `ReactNode`.
- `children` (required) accepts `ReactNode`.
- `className` (optional) accepts `string`.
- `label` (required) accepts `string`.

## Check SplitView locally

Storybook IDs: `focus-splitview--default`, `focus-splitview--empty`.

```sh
npx --no-install dsh-focus show SplitView --json
npx --no-install dsh-focus show focus-splitview--default --json
```
