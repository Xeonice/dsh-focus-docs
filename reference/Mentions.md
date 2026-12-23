# dsh Focus 2.3.1 / Mentions

Use `Mentions` from `@dsh/focus` with React 19. Insert or replace a named reference at the text cursor.

## Mentions example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Mentions } from '@dsh/focus'

export function MentionsExample() {
  return <Mentions label="提及小组" options={[{ value: 'review', label: '评审组' }]} />
}
```

## Public Mentions properties in 2.3.1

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

Storybook IDs: `focus-mentions--default`, `focus-mentions--alternative`.

```sh
npx --no-install dsh-focus show Mentions --json
npx --no-install dsh-focus show focus-mentions--default --json
```
