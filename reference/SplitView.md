# Kijun 3.4.0 / SplitView

Use `SplitView` from `@douglas-agent/kijun` with React 19. Connect Queue controls to the detail panel ID. Stack at 890px of container width. Full home pages stack at 950px of viewport width. Check long code diffs for document scroll at 951 and 1024px. For filtered approval expiry see kijun-splitview--filtered-approval. For read-only keyboard access see kijun-splitview--read-only. Test Tab, PageDown and End to the last detail even without enabled actions.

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

## Public SplitView properties in 3.4.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `panelRef` (optional) accepts `Ref<HTMLElement> | undefined`.
- `panelId` (optional) accepts `string`.
- `classNames` (optional) accepts `{ queue?: string | undefined; panel?: string | undefined; }`.
- `queue` (required) accepts `ReactNode`.
- `children` (required) accepts `ReactNode`.
- `className` (optional) accepts `string`.
- `label` (required) accepts `string`.

## Check SplitView locally

Storybook IDs: `kijun-splitview--default`, `kijun-splitview--empty`, `kijun-splitview--read-only`, `kijun-splitview--filtered-approval`.

```sh
npx --no-install kijun show SplitView --json
npx --no-install kijun show kijun-splitview--default --json
```
