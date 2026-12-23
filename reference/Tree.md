# dsh Focus 2.3.1 / Tree

Use `Tree` from `@dsh/focus` with React 19. Browse a hierarchy of expandable items.

## Tree example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Tree } from '@dsh/focus'

export function TreeExample() {
  return (
    <Tree
      label="项目"
      items={[
        { value: 'team', label: '团队', children: [{ value: 'one', label: '项目一' }] },
      ]}
    />
  )
}
```

## Public Tree properties in 2.3.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `items` (required) accepts `readonly Branch[]`.
- `value` (optional) accepts `string`.
- `defaultValue` (optional) accepts `string`. Default: `''`.
- `onChange` (optional) accepts `(value: string) => void`.
- `disabled` (optional) accepts `boolean`.
- `defaultExpanded` (optional) accepts `readonly string[]`. Default: `[]`.

## Check Tree locally

Storybook IDs: `focus-tree--default`, `focus-tree--alternative`.

```sh
npx --no-install dsh-focus show Tree --json
npx --no-install dsh-focus show focus-tree--default --json
```
