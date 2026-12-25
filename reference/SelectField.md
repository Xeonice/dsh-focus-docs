# Kijun 3.4.1 / SelectField

Use `SelectField` from `@douglas-agent/kijun` with React 19. Pick one value from a fixed set using native option children.

## SelectField example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { SelectField } from '@douglas-agent/kijun'

export function SelectFieldExample() {
  return (
    <SelectField label="范围">
      <option value="all">全部</option>
      <option value="open">待处理</option>
    </SelectField>
  )
}
```

## Public SelectField properties in 3.4.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (optional) accepts `ReactNode`.
- `aria-describedby` (optional) accepts `string`.
- `defaultValue` (optional) accepts `string | number | readonly string[] | undefined`.
- `id` (optional) accepts `string`.
- `disabled` (optional) accepts `boolean`.
- `required` (optional) accepts `boolean`.
- `value` (optional) accepts `string | number | readonly string[] | undefined`.
- `onChange` (optional) accepts `ChangeEventHandler<HTMLSelectElement, HTMLSelectElement>`.
- `label` (required) accepts `string`.
- `hint` (optional) accepts `ReactNode`.
- `error` (optional) accepts `string`.
- `ref` (optional) accepts `Ref<HTMLSelectElement> | undefined`.

## Check SelectField locally

Storybook IDs: `kijun-selectfield--default`, `kijun-selectfield--invalid`, `kijun-selectfield--disabled`.

```sh
npx --no-install kijun show SelectField --json
npx --no-install kijun show kijun-selectfield--default --json
```
