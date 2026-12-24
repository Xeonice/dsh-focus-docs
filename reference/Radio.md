# Kijun 3.1.0 / Radio

Use `Radio` from `@douglas-agent/kijun` with React 19. Choose one item from a visible option group.

## Radio example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Radio } from '@douglas-agent/kijun'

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

## Public Radio properties in 3.1.0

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

Storybook IDs: `kijun-radio--default`, `kijun-radio--alternative`.

```sh
npx --no-install kijun show Radio --json
npx --no-install kijun show kijun-radio--default --json
```
