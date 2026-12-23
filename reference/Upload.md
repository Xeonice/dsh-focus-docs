# dsh Focus 2.3.3 / Upload

Use `Upload` from `@dsh/focus` with React 19. Select files for an application-managed upload.

## Upload example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Upload } from '@dsh/focus'

export function UploadExample() {
  return <Upload label="选择附件" />
}
```

## Public Upload properties in 2.3.3

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `accept` (optional) accepts `string`. Default: `''`.
- `multiple` (optional) accepts `boolean`. Default: `false`.
- `maxBytes` (optional) accepts `number`. Default: `Infinity`.
- `disabled` (optional) accepts `boolean`.
- `files` (optional) accepts `readonly File[]`.
- `onChange` (optional) accepts `(files: File[]) => void`.

## Check Upload locally

Storybook IDs: `focus-upload--default`, `focus-upload--alternative`.

```sh
npx --no-install dsh-focus show Upload --json
npx --no-install dsh-focus show focus-upload--default --json
```
