# Kijun 3.5.0 / ChangeSummary

Use `ChangeSummary` from `@douglas-agent/kijun` with React 19. Compare redacted fields by row. Preserve missing, empty, zero and false. Use EvidenceBlock for code.

## ChangeSummary example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { ChangeSummary } from '@douglas-agent/kijun'

export function ChangeSummaryExample() {
  return <ChangeSummary caption="配置变更" rows={[{ label: '副本数', from: 0, to: 2 }]} />
}
```

## Public ChangeSummary properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `caption` (required) accepts `string`.
- `rows` (required) accepts `readonly ChangeRow[]`.
- `fieldLabel` (optional) accepts `string`. Default: `'字段'`.
- `hideCaption` (optional) accepts `boolean`. Default: `false`.
- `empty` (optional) accepts `ReactNode`. Default: `'没有变更'`.

## Check ChangeSummary locally

Storybook IDs: `kijun-changesummary--default`, `kijun-changesummary--values`, `kijun-changesummary--no-changes`.

```sh
npx --no-install kijun show ChangeSummary --json
npx --no-install kijun show kijun-changesummary--default --json
```
