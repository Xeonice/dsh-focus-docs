# Kijun 3.5.0 / Mentions

Use `Mentions` from `@douglas-agent/kijun` with React 19. Insert or replace a named reference at the text cursor.

## Mentions example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Mentions } from '@douglas-agent/kijun'

export function MentionsExample() {
  return <Mentions label="提及小组" options={[{ value: 'review', label: '评审组' }]} />
}
```

## Public Mentions properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `options` (required) accepts `readonly ChoiceOption[]`.
- `name` (optional) accepts `string`.
- `placeholder` (optional) accepts `string`.
- `disabled` (optional) accepts `boolean`.
- `value` (optional) accepts `string`.
- `defaultValue` (optional) accepts `string`.
- `onChange` (optional) accepts `(value: string) => void`.

## Check Mentions locally

Storybook IDs: `kijun-mentions--default`, `kijun-mentions--alternative`.

```sh
npx --no-install kijun show Mentions --json
npx --no-install kijun show kijun-mentions--default --json
```
