# dsh Focus 2.3.2 / TreeSelect

Use `TreeSelect` from `@dsh/focus` with React 19. Pick a value from hierarchical options.

## TreeSelect example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { TreeSelect } from '@dsh/focus'

export function TreeSelectExample() {
  return (
    <TreeSelect
      label="项目"
      items={[
        { value: 'team', label: '团队', children: [{ value: 'one', label: '项目一' }] },
      ]}
    />
  )
}
```

## Public TreeSelect properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `items` (required) accepts `readonly Branch[]`.
- `value` (optional) accepts `string`.
- `defaultValue` (optional) accepts `string`. Default: `''`.
- `onChange` (optional) accepts `(value: string) => void`.
- `disabled` (optional) accepts `boolean`.

## Check TreeSelect locally

Storybook IDs: `focus-treeselect--default`, `focus-treeselect--alternative`.

```sh
npx --no-install dsh-focus show TreeSelect --json
npx --no-install dsh-focus show focus-treeselect--default --json
```
