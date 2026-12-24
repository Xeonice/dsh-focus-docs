# Kijun 3.1.0 / TreeSelect

Use `TreeSelect` from `@douglas-agent/kijun` with React 19. Pick a value from hierarchical options.

## TreeSelect example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { TreeSelect } from '@douglas-agent/kijun'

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

## Public TreeSelect properties in 3.1.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `items` (required) accepts `readonly Branch[]`.
- `value` (optional) accepts `string`.
- `defaultValue` (optional) accepts `string`. Default: `''`.
- `onChange` (optional) accepts `(value: string) => void`.
- `disabled` (optional) accepts `boolean`.

## Check TreeSelect locally

Storybook IDs: `kijun-treeselect--default`, `kijun-treeselect--alternative`.

```sh
npx --no-install kijun show TreeSelect --json
npx --no-install kijun show kijun-treeselect--default --json
```
