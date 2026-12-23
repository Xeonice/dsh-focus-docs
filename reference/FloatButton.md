# dsh Focus 2.3.0 / FloatButton

Use `FloatButton` from `@dsh/focus` with React 19. Keep a frequently used action accessible on a long page.

## FloatButton example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { FloatButton } from '@dsh/focus'

export function FloatButtonExample() {
  return <FloatButton label="返回顶部" onClick={() => window.scrollTo({ top: 0 })} />
}
```

## Public FloatButton properties in 2.3.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `icon` (optional) accepts `ReactNode`.
- `fixed` (optional) accepts `boolean`. Default: `false`.
- `onClick` (optional) accepts `() => void`.
- `disabled` (optional) accepts `boolean`.

## Check FloatButton locally

Storybook IDs: `focus-floatbutton--default`, `focus-floatbutton--alternative`.

```sh
npx --no-install dsh-focus show FloatButton --json
npx --no-install dsh-focus show focus-floatbutton--default --json
```
