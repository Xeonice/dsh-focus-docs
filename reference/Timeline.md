# Kijun 3.2.0 / Timeline

Use `Timeline` from `@douglas-agent/kijun` with React 19. Review an ordered sequence of events.

## Timeline example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { Timeline } from '@douglas-agent/kijun'

export function TimelineExample() {
  return <Timeline items={[{ title: '创建草稿' }, { title: '提交审核' }]} />
}
```

## Public Timeline properties in 3.2.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `items` (required) accepts `readonly ({ id?: string | undefined; title: string; time?: string | undefined; timeTitle?: string | undefined; } & ({ onSelect?: undefined; detail?: ReactNode; } | { onSelect: () => void; detail?: string | undefined; }))[]`.
- `label` (optional) accepts `string`. Default: `'事件记录'`.
- `reverse` (optional) accepts `boolean`. Default: `false`.

## Check Timeline locally

Storybook IDs: `kijun-timeline--default`, `kijun-timeline--alternative`, `kijun-timeline--events`.

```sh
npx --no-install kijun show Timeline --json
npx --no-install kijun show kijun-timeline--default --json
```
