# Kijun 3.2.0 / Anchor

Use `Anchor` from `@douglas-agent/kijun` with React 19. Navigate between sections of long content.

## Anchor example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Anchor } from '@douglas-agent/kijun'

export function AnchorExample() {
  return (
    <Anchor
      label="本页"
      items={[
        { label: '摘要', href: '#summary' },
        { label: '记录', href: '#history' },
      ]}
    />
  )
}
```

## Public Anchor properties in 3.2.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `items` (required) accepts `readonly LinkItem[]`.
- `onJump` (optional) accepts `(href: string) => void`.
- `onRepeat` (optional) accepts `(href: string) => void`.
- `className` (optional) accepts `string`. Default: `''`.
- `ref` (optional) accepts `Ref<HTMLElement> | undefined`.

## Check Anchor locally

Storybook IDs: `kijun-anchor--default`, `kijun-anchor--alternative`.

```sh
npx --no-install kijun show Anchor --json
npx --no-install kijun show kijun-anchor--default --json
```
