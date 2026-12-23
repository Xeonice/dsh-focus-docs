# Kijun 3.0.0 / RecordList

Use `RecordList` from `@douglas-agent/kijun` with React 19. Show a list of related records.

## RecordList example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { RecordList } from '@douglas-agent/kijun'

export function RecordListExample() {
  return <RecordList label="记录" items={[{ id: 'a', title: '记录一' }]} />
}
```

## Public RecordList properties in 3.0.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `items` (required) accepts `readonly { id: string; title: ReactNode; description?: ReactNode; action?: ReactNode; }[]`.
- `empty` (optional) accepts `ReactNode`.

## Check RecordList locally

Storybook IDs: `kijun-recordlist--default`, `kijun-recordlist--alternative`.

```sh
npx --no-install kijun show RecordList --json
npx --no-install kijun show kijun-recordlist--default --json
```
