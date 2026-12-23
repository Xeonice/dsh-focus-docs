# dsh Focus 2.3.1 / Layout

Use `Layout` from `@dsh/focus` with React 19. Arrange content within an application shell.

## Layout example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Layout } from '@dsh/focus'

export function LayoutExample() {
  return <Layout>页面内容</Layout>
}
```

## Public Layout properties in 2.3.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `header` (optional) accepts `ReactNode`.
- `sidebar` (optional) accepts `ReactNode`.
- `footer` (optional) accepts `ReactNode`.
- `sidebarWidth` (optional) accepts `number`. Default: `216`.

## Check Layout locally

Storybook IDs: `focus-layout--default`, `focus-layout--alternative`.

```sh
npx --no-install dsh-focus show Layout --json
npx --no-install dsh-focus show focus-layout--default --json
```
