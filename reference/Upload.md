# Kijun 3.0.0 / Upload

Use `Upload` from `@douglas-agent/kijun` with React 19. Select files for an application-managed upload.

## Upload example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Upload } from '@douglas-agent/kijun'

export function UploadExample() {
  return <Upload label="选择附件" />
}
```

## Public Upload properties in 3.0.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `accept` (optional) accepts `string`. Default: `''`.
- `multiple` (optional) accepts `boolean`. Default: `false`.
- `maxBytes` (optional) accepts `number`. Default: `Infinity`.
- `disabled` (optional) accepts `boolean`.
- `files` (optional) accepts `readonly File[]`.
- `onChange` (optional) accepts `(files: File[]) => void`.

## Check Upload locally

Storybook IDs: `kijun-upload--default`, `kijun-upload--alternative`.

```sh
npx --no-install kijun show Upload --json
npx --no-install kijun show kijun-upload--default --json
```
