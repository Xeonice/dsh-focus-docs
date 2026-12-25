# Kijun 3.4.1 / KijunMark

Use `KijunMark` from `@douglas-agent/kijun` with React 19. Render the shared K symbol in a collapsed sidebar or the full wordmark in a header. Use only one form at a time.

## KijunMark example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { KijunMark } from '@douglas-agent/kijun'

export function KijunMarkExample() {
  return <KijunMark variant="wordmark" label="Kijun" />
}
```

## Public KijunMark properties in 3.4.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `color` (optional) accepts `string`.
- `height` (optional) accepts `string | number | undefined`.
- `width` (optional) accepts `string | number | undefined`.
- `variant` (optional) accepts `"symbol" | "wordmark"`. Default: `'symbol'`.
- `label` (optional) accepts `string`.

## Check KijunMark locally

Storybook IDs: `kijun-kijunmark--default`, `kijun-kijunmark--lockup`, `kijun-kijunmark--inverse`.

```sh
npx --no-install kijun show KijunMark --json
npx --no-install kijun show kijun-kijunmark--default --json
```
