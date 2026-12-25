# Kijun 3.5.0 / AppShell

Use `AppShell` from `@douglas-agent/kijun` with React 19. Mount one workspace or administration frame per application. Navigation, resizing, the narrow drawer and the account trigger share one layout. Omit this frame in a hosted page.

## AppShell example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { AppShell } from '@douglas-agent/kijun'

export function AppShellExample() {
  return (
    <AppShell
      workspace="示例团队"
      navigation={[{ label: '项目', href: '#projects', icon: 'Layers', current: true }]}
      account={{ name: '林宁', role: '管理员' }}
    >
      <h1>项目</h1>
    </AppShell>
  )
}
```

## Public AppShell properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `workspace` (required) accepts `string`.
- `navigation` (required) accepts `readonly { href: string; label: string; icon: "Activity" | "ArrowLeft" | "ArrowLeftRight" | "ArrowRight" | "ArrowUp" | "ArrowUpRight" | "Bell" | "BookOpen" | "Box" | "CalendarDays" | "ChartNoAxesColumn" | ... 60 more ... | "X"; current?: boolean | undefined; count?: number | undefined; }[]`.
- `onNavigate` (optional) accepts `(href: string) => void`.
- `onHome` (optional) accepts `() => void`.
- `account` (optional) accepts `AccountMenuProps`.
- `project` (optional) accepts `string | { value: string; options: readonly (ChoiceOption & { icon?: ReactNode; hint?: string | undefined; action?: boolean | undefined; })[]; onChange: (value: string) => void; } | undefined`.
- `environment` (optional) accepts `string`.
- `admin` (optional) accepts `boolean`. Default: `false`.
- `onSwitch` (optional) accepts `() => void`.
- `onSettings` (optional) accepts `() => void`.
- `onSearch` (optional) accepts `() => void`.
- `onToggleTheme` (optional) accepts `() => void`.
- `theme` (optional) accepts `"light" | "dark"`.
- `notifications` (optional) accepts `{ label: string; count: number; onOpen: () => void; }`.
- `labels` (optional) accepts `{ expand?: string | undefined; collapse?: string | undefined; theme?: string | undefined; }`.
- `defaultCollapsed` (optional) accepts `boolean`. Default: `true`.
- `drawerOpen` (optional) accepts `boolean`.
- `onDrawerChange` (optional) accepts `(open: boolean) => void`.
- `dismissOnBackdrop` (optional) accepts `boolean`. Default: `true`.
- `feedback` (optional) accepts `ReactNode`.
- `children` (required) accepts `ReactNode`.

## Check AppShell locally

Storybook IDs: `kijun-appshell--default`, `kijun-appshell--expanded`.

```sh
npx --no-install kijun show AppShell --json
npx --no-install kijun show kijun-appshell--default --json
```
