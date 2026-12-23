# dsh Focus 2.3.3 / Result

Use `Result` from `@dsh/focus` with React 19. Summarize the outcome of a completed process.

## Result example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Result } from '@dsh/focus'

export function ResultExample() {
  return <Result title="已提交审核" />
}
```

## Public Result properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `title` (required) accepts `string`.
- `tone` (optional) accepts `"info" | "success" | "warning" | "error"`. Default: `'info'`.
- `children` (optional) accepts `ReactNode`.
- `action` (optional) accepts `ReactNode`.

## Check Result locally

Storybook IDs: `focus-result--default`, `focus-result--alternative`.

```sh
npx --no-install dsh-focus show Result --json
npx --no-install dsh-focus show focus-result--default --json
```
