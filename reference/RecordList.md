# dsh Focus 2.3.3 / RecordList

Use `RecordList` from `@dsh/focus` with React 19. Show a list of related records.

## RecordList example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { RecordList } from '@dsh/focus'

export function RecordListExample() {
  return <RecordList label="记录" items={[{ id: 'a', title: '记录一' }]} />
}
```

## Public RecordList properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `items` (required) accepts `readonly { id: string; title: ReactNode; description?: ReactNode; action?: ReactNode; }[]`.
- `empty` (optional) accepts `ReactNode`.

## Check RecordList locally

Storybook IDs: `focus-recordlist--default`, `focus-recordlist--alternative`.

```sh
npx --no-install dsh-focus show RecordList --json
npx --no-install dsh-focus show focus-recordlist--default --json
```
