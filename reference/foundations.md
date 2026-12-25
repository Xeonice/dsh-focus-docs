# Kijun 3.5.0 / Shared design rules

Use the same monochrome hierarchy in the workspace and administration screens. Reserve semantic color for state and accompany it with text. Use the installed Theme component for light and dark mode. Never override token values or rely on internal class names.

## Use semantic CSS variables

```css
.summary {
  color: var(--ah-text-primary);
  background: var(--ah-bg-surface);
}
```

## Inspect values in the installed version

```sh
npx --no-install kijun token queue-selected --json
```

## Review a change

Check visual tokens, accessible names, focus and controlled inputs before building. Verify pointer and keyboard interaction, dismissal, both themes, narrow screens, errors and disabled states in the browser. Each application defines and tests its own business rules.

## Semantic tokens

Token | Light | Dark
--- | --- | ---
`--ah-font-sans` | `-apple-system, BlinkMacSystemFont, "SF Pro Text", "PingFang SC", "Microsoft YaHei", sans-serif, "Noto Sans CJK SC", "Source Han Sans SC"` | `-apple-system, BlinkMacSystemFont, "SF Pro Text", "PingFang SC", "Microsoft YaHei", sans-serif, "Noto Sans CJK SC", "Source Han Sans SC"`
`--ah-font-mono` | `"Geist Mono", "SFMono-Regular", "Consolas", monospace, "PingFang SC", "Microsoft YaHei", "Noto Sans CJK SC", "Source Han Sans SC"` | `"Geist Mono", "SFMono-Regular", "Consolas", monospace, "PingFang SC", "Microsoft YaHei", "Noto Sans CJK SC", "Source Han Sans SC"`
`--ah-line-body` | `1.5` | `1.5`
`--ah-line-heading` | `1.3` | `1.3`
`--ah-line-compact` | `1.35` | `1.35`
`--ah-weight-regular` | `400` | `400`
`--ah-weight-medium` | `500` | `500`
`--ah-weight-semibold` | `600` | `600`
`--ah-type-micro` | `11px` | `11px`
`--ah-type-caption` | `12px` | `12px`
`--ah-type-meta` | `13px` | `13px`
`--ah-type-control` | `13.5px` | `13.5px`
`--ah-type-body` | `14px` | `14px`
`--ah-type-label` | `15px` | `15px`
`--ah-type-section` | `17px` | `17px`
`--ah-type-list` | `19px` | `19px`
`--ah-type-form` | `21px` | `21px`
`--ah-type-detail` | `23px` | `23px`
`--ah-type-title` | `26px` | `26px`
`--ah-type-metric` | `32px` | `32px`
`--ah-space-0` | `0px` | `0px`
`--ah-space-1` | `1px` | `1px`
`--ah-space-2` | `2px` | `2px`
`--ah-space-4` | `4px` | `4px`
`--ah-space-6` | `6px` | `6px`
`--ah-space-8` | `8px` | `8px`
`--ah-space-10` | `10px` | `10px`
`--ah-space-12` | `12px` | `12px`
`--ah-space-14` | `14px` | `14px`
`--ah-space-16` | `16px` | `16px`
`--ah-space-18` | `18px` | `18px`
`--ah-space-20` | `20px` | `20px`
`--ah-space-22` | `22px` | `22px`
`--ah-space-24` | `24px` | `24px`
`--ah-space-28` | `28px` | `28px`
`--ah-space-32` | `32px` | `32px`
`--ah-space-36` | `36px` | `36px`
`--ah-space-40` | `40px` | `40px`
`--ah-space-44` | `44px` | `44px`
`--ah-space-48` | `48px` | `48px`
`--ah-space-56` | `56px` | `56px`
`--ah-space-60` | `60px` | `60px`
`--ah-space-64` | `64px` | `64px`
`--ah-space-72` | `72px` | `72px`
`--ah-space-80` | `80px` | `80px`
`--ah-control-radius` | `6px` | `6px`
`--ah-radius-item` | `8px` | `8px`
`--ah-radius` | `8px` | `8px`
`--ah-radius-detail` | `12px` | `12px`
`--ah-radius-panel` | `12px` | `12px`
`--ah-radius-action` | `6px` | `6px`
`--ah-radius-pill` | `999px` | `999px`
`--ah-motion-none` | `0ms` | `0ms`
`--ah-motion-fast` | `120ms` | `120ms`
`--ah-motion-normal` | `160ms` | `160ms`
`--ah-motion-panel` | `200ms` | `200ms`
`--ah-motion-slow` | `240ms` | `240ms`
`--ah-avatar-1-ink` | `#ffffff` | `#ffffff`
`--ah-avatar-2-ink` | `#171717` | `#171717`
`--ah-avatar-3-ink` | `#171717` | `#171717`
`--ah-layer-behind` | `-1` | `-1`
`--ah-layer-content` | `0` | `0`
`--ah-layer-raised` | `1` | `1`
`--ah-layer-sticky` | `10` | `10`
`--ah-layer-nav-mask` | `18` | `18`
`--ah-layer-nav` | `20` | `20`
`--ah-layer-menu` | `30` | `30`
`--ah-layer-mask` | `40` | `40`
`--ah-layer-dialog` | `50` | `50`
`--ah-layer-toast` | `60` | `60`
`--ah-layer-tooltip` | `70` | `70`
`--ah-focus-width` | `2px` | `2px`
`--ah-focus-offset` | `2px` | `2px`
`--ah-target-min` | `24px` | `24px`
`--ah-icon-sm` | `14px` | `14px`
`--ah-icon-md` | `16px` | `16px`
`--ah-icon-lg` | `18px` | `18px`
`--ah-icon-xl` | `20px` | `20px`
`--ah-bg-canvas` | `#fafafa` | `#0a0a0a`
`--ah-bg-surface` | `#ffffff` | `#111111`
`--ah-bg-subtle` | `#f7f7f7` | `#171717`
`--ah-bg-hover` | `#f2f2f2` | `#1f1f1f`
`--ah-bg-selected` | `#e9e9e9` | `#2e2e2e`
`--ah-bg-elevated` | `#ffffff` | `#1a1a1a`
`--ah-bg-tint` | `#f0f0f0` | `#242424`
`--ah-bg-rail` | `#ffffff` | `#0a0a0a`
`--ah-text-primary` | `#171717` | `#ededed`
`--ah-text-secondary` | `#474747` | `#c2c2c2`
`--ah-text-muted` | `#666666` | `#a1a1a1`
`--ah-text-faint` | `#8c8c8c` | `#808080`
`--ah-border-subtle` | `#f0f0f0` | `#222222`
`--ah-border-default` | `#e5e5e5` | `#2a2a2a`
`--ah-border-control` | `#d9d9d9` | `#404040`
`--ah-border-strong` | `#b4b4b4` | `#606060`
`--ah-border-field` | `#878787` | `#808080`
`--ah-action-primary-bg` | `#171717` | `#ededed`
`--ah-action-primary-text` | `#ffffff` | `#0a0a0a`
`--ah-action-primary-hover` | `#363636` | `#ffffff`
`--ah-accent-pressed` | `#0a0a0a` | `#d0d0d0`
`--ah-accent-fg` | `#171717` | `#ededed`
`--ah-accent-mark` | `#0a0a0a` | `#fafafa`
`--ah-focus-ring` | `#171717` | `#ededed`
`--ah-focus-inverse` | `#171717` | `#ededed`
`--ah-glow` | `#878787` | `#767676`
`--ah-chart` | `#282828` | `#e5e5e5`
`--ah-success` | `#087944` | `#64d99d`
`--ah-warn` | `#8b500a` | `#f6c581`
`--ah-error` | `#c72c33` | `#ff727c`
`--ah-agent-executing-fg` | `#474747` | `#d0d0d0`
`--ah-agent-waiting-fg` | `#d97706` | `#ffad33`
`--ah-good-dot` | `#17a673` | `#40d49b`
`--ah-bg-warn` | `#fff7e9` | `#30271f`
`--ah-bg-error` | `#fff1f0` | `#30191b`
`--ah-bg-positive` | `#eefbf3` | `#11291d`
`--ah-positive-ink` | `#076839` | `#64d99d`
`--ah-negative-ink` | `#b42331` | `#ff939a`
`--ah-info-ink` | `#333333` | `#d9d9d9`
`--ah-queue-fill` | `#ebebeb` | `#262626`
`--ah-queue-ink` | `#171717` | `#ededed`
`--ah-queue-icon` | `#171717` | `#ededed`
`--ah-critical-bg` | `#b42331` | `#ff9ba3`
`--ah-critical-ink` | `#ffffff` | `#3c1018`
`--ah-critical-hover` | `#9d1c29` | `#ffbdc1`
`--ah-control-checked` | `#171717` | `#ededed`
`--ah-control-check` | `#ffffff` | `#0a0a0a`
`--ah-syntax-keyword` | `#b42331` | `#ff939a`
`--ah-syntax-symbol` | `#1f56a5` | `#91baff`
`--ah-syntax-attribute` | `#8b500a` | `#f6c581`
`--ah-syntax-literal` | `#076839` | `#64d99d`
`--ah-syntax-value` | `#1f56a5` | `#91baff`
`--ah-syntax-comment` | `#666666` | `#a1a1a1`
`--ah-syntax-punctuation` | `#474747` | `#c2c2c2`
`--ah-code-surface` | `#161616` | `#161616`
`--ah-code-text` | `#ededed` | `#ededed`
`--ah-code-header` | `#2b2b2b` | `#2b2b2b`
`--ah-code-edge` | `#363636` | `#363636`
`--ah-danger-solid` | `#bd252e` | `#bd252e`
`--ah-detail-fill` | `#ebebeb` | `#262626`
`--ah-detail-text` | `#171717` | `#ededed`
`--ah-sidebar` | `228px` | `228px`
`--ah-sidebar-min` | `200px` | `200px`
`--ah-sidebar-max` | `312px` | `312px`
`--ah-rail-width` | `60px` | `60px`
`--ah-nav-drawer-width` | `236px` | `236px`
`--ah-nav-target` | `40px` | `40px`
`--ah-shell-h` | `56px` | `56px`
`--ah-shell-mobile` | `52px` | `52px`
`--ah-h` | `36px` | `36px`
`--ah-button-sm` | `30px` | `30px`
`--ah-button-gap` | `7px` | `7px`
`--ah-row` | `68px` | `68px`
`--ah-field-h` | `36px` | `36px`
`--ah-queue-search-h` | `34px` | `34px`
`--ah-queue-min` | `300px` | `300px`
`--ah-queue-max` | `370px` | `370px`
`--ah-queue-py` | `11px` | `11px`
`--ah-context-min` | `245px` | `245px`
`--ah-context-max` | `318px` | `318px`
`--ah-panel-gap` | `22px` | `22px`
`--ah-panel-inset` | `12px` | `12px`
`--ah-queue-active-bar` | `3px` | `3px`
`--ah-button-bg` | `#171717` | `#ededed`
`--ah-button-fg` | `#ffffff` | `#0a0a0a`
`--ah-button-hover` | `#363636` | `#ffffff`
`--ah-button-pressed` | `#0a0a0a` | `#d0d0d0`
`--ah-field-border` | `#878787` | `#808080`
`--ah-field-invalid` | `#c72c33` | `#ff727c`
`--ah-queue-selected-bg` | `#ebebeb` | `#262626`
`--ah-queue-selected-fg` | `#171717` | `#ededed`
`--ah-panel-bg` | `#ffffff` | `#111111`
`--ah-tab-bg` | `#f7f7f7` | `#171717`
`--ah-tab-current` | `#ffffff` | `#1a1a1a`
`--ah-diff-add` | `#eefbf3` | `#11291d`
`--ah-diff-remove` | `#fff1f0` | `#30191b`
`--ah-button-radius` | `6px` | `6px`
`--ah-button-px` | `14px` | `14px`
`--ah-field-radius` | `6px` | `6px`
`--ah-queue-radius` | `8px` | `8px`
`--ah-queue-px` | `12px` | `12px`
`--ah-panel-radius` | `12px` | `12px`
`--ah-mask` | `rgb(0 0 0 / .32)` | `rgb(0 0 0 / .62)`
`--ah-shadow` | `0 1px 2px rgb(0 0 0 / .035)` | `0 1px 2px rgb(0 0 0 / .12)`
`--ah-button-shadow` | `0 1px 2px rgb(0 0 0 / .05), inset 0 0 0 1px var(--ah-border-default)` | `0 1px 2px rgb(0 0 0 / .14), inset 0 0 0 1px var(--ah-border-control)`
`--ah-floating` | `0 0 0 1px rgb(0 0 0 / .07), 0 2px 5px rgb(0 0 0 / .05), 0 12px 30px rgb(0 0 0 / .1)` | `0 0 0 1px var(--ah-border-control), 0 10px 30px #0007`
`--ah-popup` | `0 0 0 1px rgb(0 0 0 / .08), 0 2px 6px rgb(0 0 0 / .06), 0 24px 68px rgb(0 0 0 / .2)` | `0 0 0 1px var(--ah-border-control), 0 24px 60px #0009`
`--ah-panel-shadow` | `0 0 0 1px var(--ah-border-default), 0 2px 3px rgb(0 0 0 / .025)` | `0 0 0 1px var(--ah-border-default)`
`--ah-glass` | `var(--ah-bg-surface)` | `var(--ah-bg-surface)`
`--ah-gutter` | `clamp(32px, 3.6vw, 64px)` | `clamp(32px, 3.6vw, 64px)`
`--ah-queue-width` | `clamp(var(--ah-queue-min), 24vw, var(--ah-queue-max))` | `clamp(var(--ah-queue-min), 24vw, var(--ah-queue-max))`
`--ah-split-queue-width` | `clamp(var(--ah-queue-min), 24cqi, var(--ah-queue-max))` | `clamp(var(--ah-queue-min), 24cqi, var(--ah-queue-max))`
`--ah-split-panel-py` | `clamp(22px, 2.25cqi, 38px)` | `clamp(22px, 2.25cqi, 38px)`
`--ah-split-panel-px` | `clamp(24px, 3.1cqi, 64px)` | `clamp(24px, 3.1cqi, 64px)`
`--ah-context-width` | `clamp(var(--ah-context-min), 21vw, var(--ah-context-max))` | `clamp(var(--ah-context-min), 21vw, var(--ah-context-max))`
`--ah-panel-py` | `clamp(22px, 2.25vw, 38px)` | `clamp(22px, 2.25vw, 38px)`
`--ah-panel-px` | `clamp(24px, 3.1vw, 64px)` | `clamp(24px, 3.1vw, 64px)`
`--ah-detail-p` | `clamp(18px, 1.8cqi, 29px)` | `clamp(18px, 1.8cqi, 29px)`
`--ah-queue-selected-shadow` | `inset 0 0 0 1px color-mix(in srgb, var(--ah-text-primary) 4%, transparent)` | `inset 0 0 0 1px color-mix(in srgb, var(--ah-text-primary) 4%, transparent)`
`--ah-avatar-1` | `linear-gradient(135deg, #434343, #101010)` | `linear-gradient(135deg, #434343, #101010)`
`--ah-avatar-2` | `linear-gradient(135deg, #fafafa, #dedede)` | `linear-gradient(135deg, #fafafa, #dedede)`
`--ah-avatar-3` | `linear-gradient(135deg, #dadada, #ababab)` | `linear-gradient(135deg, #dadada, #ababab)`
`--ah-avatar-shadow` | `inset 0 0 0 1px #0001` | `inset 0 0 0 1px #0001`
`--ah-switch-shadow` | `0 1px 4px #0003` | `0 1px 4px #0003`
`--ah-section-shadow` | `0 1px 2px rgb(0 0 0 / .025)` | `0 1px 2px rgb(0 0 0 / .025)`
`--ah-detail-shadow` | `0 1px 2px rgb(0 0 0 / .025)` | `0 1px 2px rgb(0 0 0 / .025)`
`--ah-search-shadow` | `0 1px 2px rgb(0 0 0 / .025)` | `0 1px 2px rgb(0 0 0 / .025)`
`--ah-tab-shadow` | `0 1px 3px #0001, 0 0 0 1px var(--ah-border-default)` | `0 1px 3px #0004, inset 0 0 0 1px var(--ah-border-default)`
