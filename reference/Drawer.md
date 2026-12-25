# Kijun 3.5.0 / Drawer

Use `Drawer` from `@douglas-agent/kijun` with React 19. Use variant="navigation" for an opaque narrow navigation drawer. It defaults to start placement, uses --ah-bg-rail and --ah-nav-drawer-width (236px), and keeps at least 32px for the backdrop. Detail drawers retain their default size. Like Dialog, Drawer falls back to its title if the focused control becomes unavailable. On dismissal restore focus to the original control if it still represents the same object.

## Drawer example

Load `@douglas-agent/kijun/kijun.css` once at the app entry. This example uses sample content.

```tsx
import { useState } from 'react'
import { Drawer, Button, Menu } from '@douglas-agent/kijun'

export function DrawerExample() {
  const [value, setValue] = useState(false)
  return (
    <>
      <Button aria-haspopup="dialog" onClick={() => setValue(true)}>
        打开导航
      </Button>
      <Drawer variant="navigation" open={value} onChange={setValue} title="项目导航">
        <Menu
          label="项目"
          items={[
            { label: '摘要', href: '#summary' },
            { label: '记录', href: '#history' },
          ]}
          onNavigate={() => setValue(false)}
        />
      </Drawer>
    </>
  )
}
```

## Public Drawer properties in 3.5.0

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `variant` (optional) accepts `"default" | "navigation"`. Default: `'default'`.
- `className` (optional) accepts `string`.
- `customHeader` (optional) accepts `boolean`.
- `initialFocus` (optional) accepts `{ readonly current: HTMLElement | null; }`.
- `label` (optional) accepts `string`.
- `title` (required) accepts `string`.
- `description` (optional) accepts `string`.
- `children` (required) accepts `ReactNode`.
- `footer` (optional) accepts `ReactNode`.
- `placement` (optional) accepts `"start" | "end"`.
- `open` (optional) accepts `boolean`.
- `dismissOnBackdrop` (optional) accepts `boolean`.
- `busy` (optional) accepts `boolean`.
- `onChange` (optional) accepts `(open: boolean) => void`.

## Check Drawer locally

Storybook IDs: `kijun-drawer--default`, `kijun-drawer--alternative`, `kijun-drawer--navigation`.

```sh
npx --no-install kijun show Drawer --json
npx --no-install kijun show kijun-drawer--default --json
```
