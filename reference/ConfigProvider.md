# Kijun 3.1.0 / ConfigProvider

Use `ConfigProvider` from `@douglas-agent/kijun` with React 19. Share interface defaults across an application or local preview.

## ConfigProvider example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { ConfigProvider } from '@douglas-agent/kijun'

export function ConfigProviderExample() {
  return (
    <ConfigProvider mode="light" locale="zh-CN">
      示例
    </ConfigProvider>
  )
}
```

## Public ConfigProvider properties in 3.1.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `children` (required) accepts `ReactNode`.
- `mode` (optional) accepts `"light" | "dark"`.
- `locale` (optional) accepts `string`. Default: `'zh-CN'`.
- `direction` (optional) accepts `"ltr" | "rtl"`. Default: `'ltr'`.
- `disabled` (optional) accepts `boolean`. Default: `false`.
- `label` (optional) accepts `string`. Default: `'表单区域'`.

## Check ConfigProvider locally

Storybook IDs: `kijun-configprovider--default`, `kijun-configprovider--alternative`.

```sh
npx --no-install kijun show ConfigProvider --json
npx --no-install kijun show kijun-configprovider--default --json
```
