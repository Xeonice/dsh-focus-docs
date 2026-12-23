# dsh Focus 2.3.2 / Timeline

Use `Timeline` from `@dsh/focus` with React 19. Review an ordered sequence of events.

## Timeline example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Timeline } from '@dsh/focus'

export function TimelineExample() {
  return <Timeline items={[{ title: '创建草稿' }, { title: '提交审核' }]} />
}
```

## Public Timeline properties in 2.3.2

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `items` (required) accepts `readonly ({ id?: string | undefined; title: string; time?: string | undefined; timeTitle?: string | undefined; } & ({ onSelect?: undefined; detail?: ReactNode; } | { onSelect: () => void; detail?: string | undefined; }))[]`.
- `label` (optional) accepts `string`. Default: `'事件记录'`.
- `reverse` (optional) accepts `boolean`. Default: `false`.

## Check Timeline locally

Storybook IDs: `focus-timeline--default`, `focus-timeline--alternative`, `focus-timeline--events`.

```sh
npx --no-install dsh-focus show Timeline --json
npx --no-install dsh-focus show focus-timeline--default --json
```
