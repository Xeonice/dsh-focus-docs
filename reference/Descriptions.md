# Kijun 3.4.0 / Descriptions

Use `Descriptions` from `@douglas-agent/kijun` with React 19. Show labelled values for a single entity.

## Descriptions example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Descriptions } from '@douglas-agent/kijun'

export function DescriptionsExample() {
  return <Descriptions items={[{ label: '范围', value: '当前项目' }]} />
}
```

## Public Descriptions properties in 3.4.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `className` (optional) accepts `string`. Default: `''`.
- `items` (required) accepts `readonly { label: string; value: ReactNode; }[]`.
- `columns` (optional) accepts `1 | 2 | 3`. Default: `2`.
- `label` (optional) accepts `string`.

## Check Descriptions locally

Storybook IDs: `kijun-descriptions--default`, `kijun-descriptions--alternative`.

```sh
npx --no-install kijun show Descriptions --json
npx --no-install kijun show kijun-descriptions--default --json
```
