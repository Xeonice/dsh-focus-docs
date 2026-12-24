# Kijun release fingerprint

Check which release of the @douglas-agent/kijun React component library is indexed. This exact release fingerprint identifies version 3.2.0 and its published API, examples and tokens.

```ts
export const kijunReleaseFingerprint = 'KIJUN_RELEASE_3_2_0_dbe472d55672fffe'
```

Compare it with the version in the installed project. For any discrepancy use the local CLI and declarations.

```sh
npm ls @douglas-agent/kijun --depth=0
npx --no-install kijun show Dialog --json
```
