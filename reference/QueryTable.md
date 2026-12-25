# Kijun 3.4.1 / QueryTable

Use `QueryTable` from `@douglas-agent/kijun` with React 19. Search, sort and paginate a local list. Pass remote.total with the current server page to skip all local transformations. The application owns requests.

## QueryTable example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { QueryTable } from '@douglas-agent/kijun'

export function QueryTableExample() {
  return (
    <QueryTable
      caption="项目清单"
      searchLabel="搜索项目"
      rows={[{ id: 'alpha' }, { id: 'beta' }]}
      columns={[{ key: 'id', label: '项目', cell: (row) => row.id, sortable: true }]}
      rowKey={(row) => row.id}
    />
  )
}
```

## Public QueryTable properties in 3.4.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `caption` (required) accepts `string`.
- `searchLabel` (required) accepts `string`.
- `placeholder` (optional) accepts `string`.
- `rows` (required) accepts `readonly T[]`.
- `rowKey` (required) accepts `(row: T) => string`.
- `columns` (required) accepts `readonly Column<T>[]`.
- `pageSize` (optional) accepts `number`. Default: `10`.
- `value` (optional) accepts `QueryState`.
- `defaultValue` (optional) accepts `QueryState`.
- `onChange` (optional) accepts `(next: QueryState) => void`.
- `remote` (optional) accepts `{ total: number; }`.
- `matches` (optional) accepts `(row: T, query: string) => boolean`.
- `compare` (optional) accepts `(a: T, b: T, key: string) => number`.
- `loading` (optional) accepts `boolean`. Default: `false`.
- `error` (optional) accepts `string`.
- `onRetry` (optional) accepts `() => void`.
- `emptyTitle` (optional) accepts `string`. Default: `'没有匹配的记录'`.
- `tools` (optional) accepts `ReactNode`.

## Check QueryTable locally

Storybook IDs: `kijun-querytable--default`, `kijun-querytable--remote`, `kijun-querytable--retry`.

```sh
npx --no-install kijun show QueryTable --json
npx --no-install kijun show kijun-querytable--default --json
```
