# Kijun 3.4.1 / BorderBeam

Use `BorderBeam` from `@douglas-agent/kijun` with React 19. Briefly highlight changed content.

## BorderBeam example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { BorderBeam } from '@douglas-agent/kijun'

export function BorderBeamExample() {
  return <BorderBeam>内容已更新</BorderBeam>
}
```

## Public BorderBeam properties in 3.4.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `active` (optional) accepts `boolean`. Default: `true`.

## Check BorderBeam locally

Storybook IDs: `kijun-borderbeam--default`, `kijun-borderbeam--alternative`.

```sh
npx --no-install kijun show BorderBeam --json
npx --no-install kijun show kijun-borderbeam--default --json
```
