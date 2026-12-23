# dsh Focus 2.3.1 / Collapse

Use `Collapse` from `@dsh/focus` with React 19. Disclose additional information under a title.

## Collapse example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Collapse } from '@dsh/focus'

export function CollapseExample() {
  return <Collapse title="查看说明">这里显示补充信息。</Collapse>
}
```

## Public Collapse properties in 2.3.1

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

Storybook IDs: `focus-collapse--default`, `focus-collapse--alternative`.

```sh
npx --no-install dsh-focus show Collapse --json
npx --no-install dsh-focus show focus-collapse--default --json
```
