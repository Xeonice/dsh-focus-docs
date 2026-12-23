# dsh Focus 2.3.1 / Steps

Use `Steps` from `@dsh/focus` with React 19. Show progress through an ordered workflow.

## Steps example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Steps } from '@dsh/focus'

export function StepsExample() {
  return <Steps items={['填写', '确认', '结果']} current={1} />
}
```

## Public Steps properties in 2.3.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `items` (required) accepts `readonly string[]`.
- `current` (required) accepts `number`.
- `error` (optional) accepts `boolean`. Default: `false`.
- `label` (optional) accepts `string`. Default: `'操作步骤'`.
- `onChange` (optional) accepts `(index: number) => void`.

## Check Steps locally

Storybook IDs: `focus-steps--default`, `focus-steps--alternative`.

```sh
npx --no-install dsh-focus show Steps --json
npx --no-install dsh-focus show focus-steps--default --json
```
