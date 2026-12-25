# Kijun 3.4.0 / Statistic

Use `Statistic` from `@douglas-agent/kijun` with React 19. Display a labelled metric.

## Statistic example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Statistic } from '@douglas-agent/kijun'

export function StatisticExample() {
  return <Statistic label="待处理" value={12} />
}
```

## Public Statistic properties in 3.4.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `value` (required) accepts `number | null`.
- `precision` (optional) accepts `number`. Default: `0`.
- `suffix` (optional) accepts `string`.
- `locale` (optional) accepts `string`. Default: `'zh-CN'`.
- `hint` (optional) accepts `string`.

## Check Statistic locally

Storybook IDs: `kijun-statistic--default`, `kijun-statistic--alternative`.

```sh
npx --no-install kijun show Statistic --json
npx --no-install kijun show kijun-statistic--default --json
```
