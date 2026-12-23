# dsh Focus 2.3.1 / QRCode

Use `QRCode` from `@dsh/focus` with React 19. Encode a value as a labelled QR code.

## QRCode example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { QRCode } from '@dsh/focus'

export function QRCodeExample() {
  return <QRCode label="示例编号" value="example-1" />
}
```

## Public QRCode properties in 2.3.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `value` (required) accepts `string`.
- `label` (required) accepts `string`.
- `size` (optional) accepts `number`. Default: `144`.
- `level` (optional) accepts `"L" | "M" | "Q" | "H"`. Default: `'M'`.

## Check QRCode locally

Storybook IDs: `focus-qrcode--default`, `focus-qrcode--alternative`.

```sh
npx --no-install dsh-focus show QRCode --json
npx --no-install dsh-focus show focus-qrcode--default --json
```
