# dsh Focus 2.3.3 / Anchor

Use `Anchor` from `@dsh/focus` with React 19. Navigate between sections of long content.

## Anchor example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Anchor } from '@dsh/focus'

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

## Public Anchor properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `items` (required) accepts `readonly LinkItem[]`.
- `onJump` (optional) accepts `(href: string) => void`.
- `onRepeat` (optional) accepts `(href: string) => void`.
- `className` (optional) accepts `string`. Default: `''`.
- `ref` (optional) accepts `Ref<HTMLElement> | undefined`.

## Check Anchor locally

Storybook IDs: `focus-anchor--default`, `focus-anchor--alternative`.

```sh
npx --no-install dsh-focus show Anchor --json
npx --no-install dsh-focus show focus-anchor--default --json
```
