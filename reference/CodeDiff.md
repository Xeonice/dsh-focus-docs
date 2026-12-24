# Kijun 3.1.0 / CodeDiff

Use `CodeDiff` from `@douglas-agent/kijun` with React 19. Review line changes before approval or during audit.

## CodeDiff example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { CodeDiff } from '@douglas-agent/kijun'

export function CodeDiffExample() {
  return (
    <CodeDiff
      label="标题变更"
      lines={[
        { kind: 'remove', text: '旧标题' },
        { kind: 'add', text: '新标题' },
      ]}
    />
  )
}
```

## Public CodeDiff properties in 3.1.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `actions` (optional) accepts `ReactNode`.
- `lineNumbers` (optional) accepts `boolean`.
- `label` (required) accepts `string`.
- `lines` (required) accepts `readonly DiffLine[]`.

## Check CodeDiff locally

Storybook IDs: `kijun-codediff--default`, `kijun-codediff--long-line`, `kijun-codediff--literal`.

```sh
npx --no-install kijun show CodeDiff --json
npx --no-install kijun show kijun-codediff--default --json
```
