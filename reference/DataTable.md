# dsh Focus 2.3.3 / DataTable

Use `DataTable` from `@dsh/focus` with React 19. Compare structured rows with headers, a caption and stable row keys.

## DataTable example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { DataTable } from '@dsh/focus'

export function DataTableExample() {
  return (
    <DataTable
      caption="项目"
      rows={[{ id: 'a', title: '示例一' }]}
      rowKey={(row) => row.id}
      columns={[{ key: 'title', label: '名称', cell: (row) => row.title }]}
    />
  )
}
```

## Public DataTable properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `className` (optional) accepts `string`.
- `hideCaption` (optional) accepts `boolean`.
- `responsive` (optional) accepts `boolean`. Default: `false`.
- `caption` (required) accepts `string`.
- `columns` (required) accepts `readonly Column<T>[]`.
- `rows` (required) accepts `readonly T[]`.
- `rowKey` (required) accepts `(row: T) => string`.
- `sort` (optional) accepts `SortOrder`.
- `onSort` (optional) accepts `(sort: SortOrder) => void`.
- `empty` (optional) accepts `ReactNode`.

## Check DataTable locally

Storybook IDs: `focus-datatable--default`, `focus-datatable--empty`, `focus-datatable--fixed`, `focus-datatable--responsive`.

```sh
npx --no-install dsh-focus show DataTable --json
npx --no-install dsh-focus show focus-datatable--default --json
```
