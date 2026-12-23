# dsh Focus 2.3.1 / Icon

Use `Icon` from `@dsh/focus` with React 19. Choose a named icon from the public icon set.

## Icon example

Load `@dsh/focus/focus.css` once at the app entry. This example uses sample content.

```tsx
import { Icon } from '@dsh/focus'

export function IconExample() {
  return <Icon name="Check" />
}
```

## Public Icon properties in 2.3.1

Confirm inherited props and related types against the installed declarations. Discriminated unions may require a combination of options.

- `name` (required) accepts `"Activity" | "ArrowLeft" | "ArrowLeftRight" | "ArrowRight" | "ArrowUp" | "ArrowUpRight" | "Bell" | "BookOpen" | "Box" | "CalendarDays" | "ChartNoAxesColumn" | "ChartNoAxesCombined" | "Check" | "CheckCircle2" | "ChevronDown" | "ChevronRight" | "ChevronUp" | "ChevronsUpDown" | "CircleCheck" | "CircleHelp" | "Clock3" | "Code2" | "CodeXml" | "Copy" | "CornerDownLeft" | "Cpu" | "Database" | "Download" | "Expand" | "ExternalLink" | "FileCheck2" | "FileClock" | "FileSearch" | "FileText" | "GitBranch" | "GitPullRequestArrow" | "Globe" | "Hash" | "History" | "House" | "Inbox" | "Layers" | "LayoutGrid" | "Link" | "Link2" | "ListFilter" | "Lock" | "LockKeyhole" | "Menu" | "Moon" | "Network" | "PanelLeft" | "Pause" | "Pencil" | "Play" | "Plus" | "RefreshCw" | "RotateCcw" | "Ruler" | "Search" | "Settings" | "Settings2" | "ShieldAlert" | "ShieldCheck" | "SlidersHorizontal" | "Square" | "SquareTerminal" | "Sun" | "TestTubeDiagonal" | "Timer" | "Waypoints" | "X"`.
- `size` (optional) accepts `number`. Default: `16`.
- `className` (optional) accepts `string`.
- `label` (optional) accepts `string`.

## Check Icon locally

Storybook IDs: `focus-icon--default`, `focus-icon--alternative`.

```sh
npx --no-install dsh-focus show Icon --json
npx --no-install dsh-focus show focus-icon--default --json
```
