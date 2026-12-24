# Kijun 3.2.0 / QRCode

Use `QRCode` from `@douglas-agent/kijun` with React 19. Encode a value as a labelled QR code.

## QRCode example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { QRCode } from '@douglas-agent/kijun'

export function QRCodeExample() {
  return <QRCode label="示例编号" value="example-1" />
}
```

## Public QRCode properties in 3.2.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `value` (required) accepts `string`.
- `label` (required) accepts `string`.
- `size` (optional) accepts `number`. Default: `144`.
- `level` (optional) accepts `"L" | "M" | "Q" | "H"`. Default: `'M'`.

## Check QRCode locally

Storybook IDs: `kijun-qrcode--default`, `kijun-qrcode--alternative`.

```sh
npx --no-install kijun show QRCode --json
npx --no-install kijun show kijun-qrcode--default --json
```
