# dsh Focus 2.3.3 / Transfer

Use `Transfer` from `@dsh/focus` with React 19. Move selected entries between two collections.

## Transfer example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Transfer } from '@dsh/focus'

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

## Public Transfer properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `items` (required) accepts `readonly ChoiceOption[]`.
- `value` (optional) accepts `readonly string[]`.
- `defaultValue` (optional) accepts `readonly string[]`. Default: `[]`.
- `onChange` (optional) accepts `(keys: string[]) => void`.
- `disabled` (optional) accepts `boolean`.

## Check Transfer locally

Storybook IDs: `focus-transfer--default`, `focus-transfer--alternative`.

```sh
npx --no-install dsh-focus show Transfer --json
npx --no-install dsh-focus show focus-transfer--default --json
```
