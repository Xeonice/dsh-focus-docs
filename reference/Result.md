# Kijun 3.0.1 / Result

Use `Result` from `@douglas-agent/kijun` with React 19. Summarize the outcome of a completed process.

## Result example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Result } from '@douglas-agent/kijun'

export function ResultExample() {
  return <Result title="已提交审核" />
}
```

## Public Result properties in 3.0.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `title` (required) accepts `string`.
- `tone` (optional) accepts `"info" | "success" | "warning" | "error"`. Default: `'info'`.
- `children` (optional) accepts `ReactNode`.
- `action` (optional) accepts `ReactNode`.

## Check Result locally

Storybook IDs: `kijun-result--default`, `kijun-result--alternative`.

```sh
npx --no-install kijun show Result --json
npx --no-install kijun show kijun-result--default --json
```
