# Kijun 3.2.0 / Layout

Use `Layout` from `@douglas-agent/kijun` with React 19. Arrange content within an application shell.

## Layout example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Layout } from '@douglas-agent/kijun'

export function LayoutExample() {
  return <Layout>页面内容</Layout>
}
```

## Public Layout properties in 3.2.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `header` (optional) accepts `ReactNode`.
- `sidebar` (optional) accepts `ReactNode`.
- `footer` (optional) accepts `ReactNode`.
- `sidebarWidth` (optional) accepts `number`. Default: `216`.

## Check Layout locally

Storybook IDs: `kijun-layout--default`, `kijun-layout--alternative`.

```sh
npx --no-install kijun show Layout --json
npx --no-install kijun show kijun-layout--default --json
```
