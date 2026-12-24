# Kijun 3.1.0 / SplitView

Use `SplitView` from `@douglas-agent/kijun` with React 19. Place an embedded queue beside its detail panel. Connect controls to the panel ID. Stack at 890px of container width. A full home page uses the 950px viewport breakpoint instead.

## SplitView example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { SplitView } from '@douglas-agent/kijun'

export function SplitViewExample() {
  return (
    <SplitView label="详情" queue={<span>列表</span>}>
      选中项的内容
    </SplitView>
  )
}
```

## Public SplitView properties in 3.1.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `panelId` (optional) accepts `string`.
- `classNames` (optional) accepts `{ queue?: string | undefined; panel?: string | undefined; }`.
- `queue` (required) accepts `ReactNode`.
- `children` (required) accepts `ReactNode`.
- `className` (optional) accepts `string`.
- `label` (required) accepts `string`.

## Check SplitView locally

Storybook IDs: `kijun-splitview--default`, `kijun-splitview--empty`.

```sh
npx --no-install kijun show SplitView --json
npx --no-install kijun show kijun-splitview--default --json
```
