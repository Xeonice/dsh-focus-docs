# Kijun 3.4.1 / EvidenceBlock

Use `EvidenceBlock` from `@douglas-agent/kijun` with React 19. Show redacted text, logs or a diff. Copy errors stay visible and long evidence scrolls locally with the keyboard.

## EvidenceBlock example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { EvidenceBlock } from '@douglas-agent/kijun'

export function EvidenceBlockExample() {
  return <EvidenceBlock title="构建日志" text="检查完成" format="log" />
}
```

## Public EvidenceBlock properties in 3.4.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `title` (required) accepts `string`.
- `text` (required) accepts `string | readonly DiffLine[]`.
- `format` (optional) accepts `"text" | "log" | "diff"`. Default: `'text'`.
- `lineNumbers` (optional) accepts `boolean`. Default: `false`.
- `copyable` (optional) accepts `boolean`. Default: `true`.
- `onCopy` (optional) accepts `(text: string) => void | Promise<void>`.

## Check EvidenceBlock locally

Storybook IDs: `kijun-evidenceblock--default`, `kijun-evidenceblock--long-log`, `kijun-evidenceblock--difference`, `kijun-evidenceblock--copy-failed`.

```sh
npx --no-install kijun show EvidenceBlock --json
npx --no-install kijun show kijun-evidenceblock--default --json
```
