# Kijun 3.4.1 / Status

Use `Status` from `@douglas-agent/kijun` with React 19. Pair a short status label with a visual indicator.

## Status example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Status } from '@douglas-agent/kijun'

export function StatusExample() {
  return <Status label="已完成" tone="positive" />
}
```

## Public Status properties in 3.4.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `status` (optional) accepts `"aborted" | "budget_exceeded" | "failed" | "paused" | "planning" | "queued" | "running" | "succeeded" | "waiting_approval" | "waiting_input"`.
- `label` (optional) accepts `string`.
- `tone` (optional) accepts `"neutral" | "active" | "waiting" | "positive" | "negative"`.
- `className` (optional) accepts `string`.

## Check Status locally

Storybook IDs: `kijun-status--default`, `kijun-status--lifecycle`, `kijun-status--resources`.

```sh
npx --no-install kijun show Status --json
npx --no-install kijun show kijun-status--default --json
```
