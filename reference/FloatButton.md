# Kijun 3.5.0 / FloatButton

Use `FloatButton` from `@douglas-agent/kijun` with React 19. Keep a frequently used action accessible on a long page.

## FloatButton example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { FloatButton } from '@douglas-agent/kijun'

export function FloatButtonExample() {
  return <FloatButton label="返回顶部" onClick={() => window.scrollTo({ top: 0 })} />
}
```

## Public FloatButton properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `icon` (optional) accepts `ReactNode`.
- `fixed` (optional) accepts `boolean`. Default: `false`.
- `onClick` (optional) accepts `() => void`.
- `disabled` (optional) accepts `boolean`.

## Check FloatButton locally

Storybook IDs: `kijun-floatbutton--default`, `kijun-floatbutton--alternative`.

```sh
npx --no-install kijun show FloatButton --json
npx --no-install kijun show kijun-floatbutton--default --json
```
