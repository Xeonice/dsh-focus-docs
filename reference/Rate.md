# Kijun 3.2.0 / Rate

Use `Rate` from `@douglas-agent/kijun` with React 19. Collect a rating.

## Rate example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Rate } from '@douglas-agent/kijun'

export function RateExample() {
  return <Rate label="有用程度" />
}
```

## Public Rate properties in 3.2.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `name` (optional) accepts `string`.
- `disabled` (optional) accepts `boolean`.
- `value` (optional) accepts `number`.
- `defaultValue` (optional) accepts `number`. Default: `0`.
- `count` (optional) accepts `number`. Default: `5`.
- `onChange` (optional) accepts `(score: number) => void`.

## Check Rate locally

Storybook IDs: `kijun-rate--default`, `kijun-rate--alternative`.

```sh
npx --no-install kijun show Rate --json
npx --no-install kijun show kijun-rate--default --json
```
