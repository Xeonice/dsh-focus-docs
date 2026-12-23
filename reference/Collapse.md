# Kijun 3.0.0 / Collapse

Use `Collapse` from `@douglas-agent/kijun` with React 19. Disclose additional information under a title.

## Collapse example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Collapse } from '@douglas-agent/kijun'

export function CollapseExample() {
  return <Collapse title="查看说明">这里显示补充信息。</Collapse>
}
```

## Public Collapse properties in 3.0.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `title` (required) accepts `ReactNode`.
- `children` (required) accepts `ReactNode`.
- `open` (optional) accepts `boolean`.
- `defaultOpen` (optional) accepts `boolean`. Default: `false`.
- `onChange` (optional) accepts `(open: boolean) => void`.
- `disabled` (optional) accepts `boolean`.
- `plain` (optional) accepts `boolean`. Default: `false`.
- `className` (optional) accepts `string`. Default: `''`.

## Check Collapse locally

Storybook IDs: `kijun-collapse--default`, `kijun-collapse--alternative`.

```sh
npx --no-install kijun show Collapse --json
npx --no-install kijun show kijun-collapse--default --json
```
