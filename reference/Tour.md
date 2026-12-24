# Kijun 3.1.0 / Tour

Use `Tour` from `@douglas-agent/kijun` with React 19. Explain parts of an existing interface in sequence.

## Tour example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Tour } from '@douglas-agent/kijun'

export function TourExample() {
  return (
    <Tour
      label="介绍"
      steps={[
        { title: '摘要', description: '先了解范围。' },
        { title: '详情', description: '再查看变化。' },
      ]}
    />
  )
}
```

## Public Tour properties in 3.1.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `label` (required) accepts `string`.
- `steps` (required) accepts `readonly { title: string; description: string; target?: string | undefined; }[]`.
- `children` (optional) accepts `ReactNode`.
- `onFinish` (optional) accepts `() => void`.

## Check Tour locally

Storybook IDs: `kijun-tour--default`, `kijun-tour--alternative`.

```sh
npx --no-install kijun show Tour --json
npx --no-install kijun show kijun-tour--default --json
```
