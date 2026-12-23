# dsh Focus 2.3.1 / Status

Use `Status` from `@dsh/focus` with React 19. Pair a short status label with a visual indicator.

## Status example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Status } from '@dsh/focus'

export function StatusExample() {
  return <Status label="已完成" tone="positive" />
}
```

## Public Status properties in 2.3.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `status` (optional) accepts `"aborted" | "budget_exceeded" | "failed" | "paused" | "planning" | "queued" | "running" | "succeeded" | "waiting_approval" | "waiting_input"`.
- `label` (optional) accepts `string`.
- `tone` (optional) accepts `"neutral" | "active" | "waiting" | "positive" | "negative"`.
- `className` (optional) accepts `string`.

## Check Status locally

Storybook IDs: `focus-status--default`, `focus-status--lifecycle`, `focus-status--resources`.

```sh
npx --no-install dsh-focus show Status --json
npx --no-install dsh-focus show focus-status--default --json
```
