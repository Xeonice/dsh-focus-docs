# dsh Focus 2.3.1 / App

Use `App` from `@dsh/focus` with React 19. Provide application-scoped feedback surfaces.

## App example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { App } from '@dsh/focus'

export function AppExample() {
  return <App>工作区</App>
}
```

## Public App properties in 2.3.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `((feedback: FeedbackActions) => ReactNode) | ReactNode`.
- `duration` (optional) accepts `number`. Default: `3000`.

## Check App locally

Storybook IDs: `focus-app--default`, `focus-app--alternative`.

```sh
npx --no-install dsh-focus show App --json
npx --no-install dsh-focus show focus-app--default --json
```
