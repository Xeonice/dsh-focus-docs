# Kijun 3.5.0 / Progress

Use `Progress` from `@douglas-agent/kijun` with React 19. Show a known completion value.

## Progress example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Progress } from '@douglas-agent/kijun'

export function ProgressExample() {
  return <Progress label="已完成" value={64} />
}
```

## Public Progress properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `value` (required) accepts `number`.
- `max` (optional) accepts `number`. Default: `100`.
- `showText` (optional) accepts `boolean`. Default: `true`.

## Check Progress locally

Storybook IDs: `kijun-progress--default`, `kijun-progress--alternative`.

```sh
npx --no-install kijun show Progress --json
npx --no-install kijun show kijun-progress--default --json
```
