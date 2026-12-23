# dsh Focus 2.3.1 / Affix

Use `Affix` from `@dsh/focus` with React 19. Keep a control visible within a scrolling section.

## Affix example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Affix } from '@dsh/focus'

export function AffixExample() {
  return <Affix>筛选条件</Affix>
}
```

## Public Affix properties in 2.3.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `edge` (optional) accepts `"top" | "bottom"`. Default: `'top'`.
- `offset` (optional) accepts `number`. Default: `0`.

## Check Affix locally

Storybook IDs: `focus-affix--default`, `focus-affix--alternative`.

```sh
npx --no-install dsh-focus show Affix --json
npx --no-install dsh-focus show focus-affix--default --json
```
