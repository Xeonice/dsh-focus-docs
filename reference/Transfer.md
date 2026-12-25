# Kijun 3.4.0 / Transfer

Use `Transfer` from `@douglas-agent/kijun` with React 19. Move selected entries between two collections.

## Transfer example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Transfer } from '@douglas-agent/kijun'

export function TransferExample() {
  return (
    <Transfer
      label="选择项目"
      items={[
        { value: 'a', label: '项目一' },
        { value: 'b', label: '项目二' },
      ]}
    />
  )
}
```

## Public Transfer properties in 3.4.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `items` (required) accepts `readonly ChoiceOption[]`.
- `value` (optional) accepts `readonly string[]`.
- `defaultValue` (optional) accepts `readonly string[]`. Default: `[]`.
- `onChange` (optional) accepts `(keys: string[]) => void`.
- `disabled` (optional) accepts `boolean`.

## Check Transfer locally

Storybook IDs: `kijun-transfer--default`, `kijun-transfer--alternative`.

```sh
npx --no-install kijun show Transfer --json
npx --no-install kijun show kijun-transfer--default --json
```
