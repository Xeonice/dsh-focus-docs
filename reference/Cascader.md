# Kijun 3.5.0 / Cascader

Use `Cascader` from `@douglas-agent/kijun` with React 19. Select a hierarchical path one level at a time.

## Cascader example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Cascader } from '@douglas-agent/kijun'

export function CascaderExample() {
  return (
    <Cascader
      label="选择项目"
      options={[
        { value: 'team', label: '团队', children: [{ value: 'one', label: '项目一' }] },
      ]}
    />
  )
}
```

## Public Cascader properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `options` (required) accepts `readonly Branch[]`.
- `value` (optional) accepts `readonly string[]`.
- `defaultValue` (optional) accepts `readonly string[]`. Default: `[]`.
- `onChange` (optional) accepts `(path: string[]) => void`.
- `disabled` (optional) accepts `boolean`.

## Check Cascader locally

Storybook IDs: `kijun-cascader--default`, `kijun-cascader--alternative`.

```sh
npx --no-install kijun show Cascader --json
npx --no-install kijun show kijun-cascader--default --json
```
