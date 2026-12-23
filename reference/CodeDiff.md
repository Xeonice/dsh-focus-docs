# dsh Focus 2.3.3 / CodeDiff

Use `CodeDiff` from `@dsh/focus` with React 19. Review line changes before approval or during audit.

## CodeDiff example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { CodeDiff } from '@dsh/focus'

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

## Public CodeDiff properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `actions` (optional) accepts `ReactNode`.
- `lineNumbers` (optional) accepts `boolean`.
- `label` (required) accepts `string`.
- `lines` (required) accepts `readonly DiffLine[]`.

## Check CodeDiff locally

Storybook IDs: `focus-codediff--default`, `focus-codediff--long-line`, `focus-codediff--literal`.

```sh
npx --no-install dsh-focus show CodeDiff --json
npx --no-install dsh-focus show focus-codediff--default --json
```
