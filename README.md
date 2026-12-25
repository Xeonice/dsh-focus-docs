# Kijun · 3.5.0

Reference for the `@douglas-agent/kijun` React 19 design system. This repository contains public documentation and a project Skill. Install the matching component package from npm in the application directory.

```sh
npm install --save-exact @douglas-agent/kijun@3.5.0
npx --no-install kijun init src
```

Browse the [design rules and tokens](reference/foundations.md), [component examples](reference/) and [release fingerprint](reference/release.md). The release contains 95 components, 663 documented properties and 234 Storybook examples.

## Agent setup

Copy [skills/kijun-design](skills/kijun-design/) to `.agents/skills/kijun-design/` in a project using the same version. Preserve local changes. If the installed package includes the CLI, run the preview first.

```sh
npx --no-install kijun skill --dry-run
npx --no-install kijun skill
npx --no-install kijun preflight ui --layout standalone --json
npx --no-install kijun check --json
```

The Context7 library ID for this repository is `/xeonice/kijun-docs`. If search is unavailable or out of date, check the local CLI and Storybook. Use only public component names and properties in remote queries.

Send redacted reports to your project maintainer through the approved private channel. Do not open public issues containing application data.

## Index updates

Each release on main triggers [Sync Context7](.github/workflows/context7.yml). The job checks that the tag and published files match, then waits until a live query returns the [expected fingerprint](reference/release.md). Consumer projects do not publish this reference or receive its release credentials.

Generated from the component release. Changes belong in the source design system.
