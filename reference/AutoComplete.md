# Kijun 3.1.0 / AutoComplete

Use `AutoComplete` from `@douglas-agent/kijun` with React 19. Suggest known values while the user types.

## AutoComplete example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { AutoComplete } from '@douglas-agent/kijun'

export function AutoCompleteExample() {
  return (
    <AutoComplete
      label="筛选"
      options={[
        { value: 'all', label: '全部' },
        { value: 'open', label: '待处理' },
      ]}
    />
  )
}
```

## Public AutoComplete properties in 3.1.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `options` (required) accepts `readonly ChoiceOption[]`.
- `name` (optional) accepts `string`.
- `placeholder` (optional) accepts `string`.
- `disabled` (optional) accepts `boolean`.
- `value` (optional) accepts `string`.
- `defaultValue` (optional) accepts `string`.
- `onChange` (optional) accepts `(value: string) => void`.

## Check AutoComplete locally

Storybook IDs: `kijun-autocomplete--default`, `kijun-autocomplete--alternative`.

```sh
npx --no-install kijun show AutoComplete --json
npx --no-install kijun show kijun-autocomplete--default --json
```
