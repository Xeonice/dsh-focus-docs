# Kijun 3.4.0 / Steps

Use `Steps` from `@douglas-agent/kijun` with React 19. Show progress through an ordered workflow.

## Steps example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Steps } from '@douglas-agent/kijun'

export function StepsExample() {
  return <Steps items={['填写', '确认', '结果']} current={1} />
}
```

## Public Steps properties in 3.4.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `items` (required) accepts `readonly string[]`.
- `current` (required) accepts `number`.
- `error` (optional) accepts `boolean`. Default: `false`.
- `label` (optional) accepts `string`. Default: `'操作步骤'`.
- `onChange` (optional) accepts `(index: number) => void`.

## Check Steps locally

Storybook IDs: `kijun-steps--default`, `kijun-steps--alternative`.

```sh
npx --no-install kijun show Steps --json
npx --no-install kijun show kijun-steps--default --json
```
