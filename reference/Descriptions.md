# dsh Focus 2.3.2 / Descriptions

Use `Descriptions` from `@dsh/focus` with React 19. Show labelled values for a single entity.

## Descriptions example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Descriptions } from '@dsh/focus'

export function DescriptionsExample() {
  return <Descriptions items={[{ label: '范围', value: '当前项目' }]} />
}
```

## Public Descriptions properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `className` (optional) accepts `string`. Default: `''`.
- `items` (required) accepts `readonly { label: string; value: ReactNode; }[]`.
- `columns` (optional) accepts `1 | 2 | 3`. Default: `2`.
- `label` (optional) accepts `string`.

## Check Descriptions locally

Storybook IDs: `focus-descriptions--default`, `focus-descriptions--alternative`.

```sh
npx --no-install dsh-focus show Descriptions --json
npx --no-install dsh-focus show focus-descriptions--default --json
```
