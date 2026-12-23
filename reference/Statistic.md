# dsh Focus 2.3.2 / Statistic

Use `Statistic` from `@dsh/focus` with React 19. Display a labelled metric.

## Statistic example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Statistic } from '@dsh/focus'

export function StatisticExample() {
  return <Statistic label="待处理" value={12} />
}
```

## Public Statistic properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `value` (required) accepts `number | null`.
- `precision` (optional) accepts `number`. Default: `0`.
- `suffix` (optional) accepts `string`.
- `locale` (optional) accepts `string`. Default: `'zh-CN'`.
- `hint` (optional) accepts `string`.

## Check Statistic locally

Storybook IDs: `focus-statistic--default`, `focus-statistic--alternative`.

```sh
npx --no-install dsh-focus show Statistic --json
npx --no-install dsh-focus show focus-statistic--default --json
```
