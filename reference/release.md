# dsh Focus release fingerprint

Check which release of the @dsh/focus React component library is indexed. This exact release fingerprint identifies version 2.3.0 and its published API, examples and tokens.

```ts
export const dshFocusReleaseFingerprint = 'DSH_FOCUS_RELEASE_2_3_0_eec17e406cf56ad1'
```

Compare it with the version in the installed project. For any discrepancy use the local CLI and declarations.

```sh
npm ls @dsh/focus --depth=0
npx --no-install dsh-focus show Dialog --json
```
