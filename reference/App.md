# Kijun 3.2.0 / App

Use `App` from `@douglas-agent/kijun` with React 19. Provide application-scoped feedback surfaces.

## App example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { App } from '@douglas-agent/kijun'

export function AppExample() {
  return <App>工作区</App>
}
```

## Public App properties in 3.2.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `((feedback: FeedbackActions) => ReactNode) | ReactNode`.
- `duration` (optional) accepts `number`. Default: `3000`.

## Check App locally

Storybook IDs: `kijun-app--default`, `kijun-app--alternative`.

```sh
npx --no-install kijun show App --json
npx --no-install kijun show kijun-app--default --json
```
