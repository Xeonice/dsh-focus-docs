# dsh Focus 2.3.0 / Radio

Use `Radio` from `@dsh/focus` with React 19. Choose one item from a visible option group.

## Radio example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Radio } from '@dsh/focus'

export function RadioExample() {
  return (
    <Radio
      label="范围"
      options={[
        { value: 'all', label: '全部' },
        { value: 'open', label: '待处理' },
      ]}
    />
  )
}
```

## Public Radio properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `name` (optional) accepts `string`.
- `disabled` (optional) accepts `boolean`.
- `value` (optional) accepts `string`.
- `defaultValue` (optional) accepts `string`. Default: `''`.
- `onChange` (optional) accepts `(value: string) => void`.
- `options` (required) accepts `readonly (ChoiceOption & { description?: string | undefined; })[]`.
- `vertical` (optional) accepts `boolean`. Default: `false`.
- `required` (optional) accepts `boolean`.

## Check Radio locally

Storybook IDs: `focus-radio--default`, `focus-radio--alternative`.

```sh
npx --no-install dsh-focus show Radio --json
npx --no-install dsh-focus show focus-radio--default --json
```
