# Downstream notification extensions

This fork tracks stable upstream GPUI Kit v0.12.0 and preserves additive notification APIs used by NxTools. It is not an upstream release or a separate GPUI platform backend. Upstream history, dependency versions and licenses are retained; no Fast feature is enabled by the downstream extensions.

## Public API

### gpui-component
- `Notification::duration(self, duration: Duration) -> Self`: snapshots an optional in-app timeout into the original ToastManager at admission. Unconfigured callers retain five seconds; `autohide(false)` remains persistent; OS delivery remains platform-owned.
- `Notification::header_action(self, action: impl Fn(&mut Self, &mut Window, &mut Context<Self>) -> AnyElement + 'static) -> Self`: optional compact action immediately before original Close. It shares hover visibility, stays visible while either header control has keyboard focus, is omitted during exit, and does not change automatic dismissal. Callers retain action state and stop click propagation when appropriate.

## Provenance and boundaries

- Stable v0.12.0 maps to upstream commit `7fa360ad951364126c9d76b4842e2765b054c19f`. The stable tag is merged normally with downstream main `d5e37b9cc43d34c7b94ba95f36ef8686abc5493a`; original upstream and downstream histories remain ancestors.
- Duration and header-action extensions retain their separate original commits. The only downstream component implementation delta is `crates/component/src/notification.rs`.
- Upstream 0.12.0 logical spacing/insets, Close accessible name, modal layer ordering and `fully_visible_bounds().size` correction are preserved.
- Clipboard business logic is absent. Applications choose payload, platform write/result handling, localization and content reservation; this component only exposes the generic header slot. No global shortcut, extra display timer or clipboard transport is introduced.
- NxTools dependency resolution remains independent: published 0.12.0 crates plus local path patches, not this fork's main branch. The application Markdown editor is not part of this fork.

## Related external Windows patch

NxTools carries a separate patch to crates.io `gpui-pre-windows = 0.3.15`: WM_MOUSEACTIVATE reads live GWL_EXSTYLE, returns MA_NOACTIVATE for WS_EX_NOACTIVATE and otherwise MA_ACTIVATE. This GPUI/Zed adapter is not embedded or activated here. Its immutable release identity and reproducible replacement are archived under `downstream/external/`; the earlier 0.3.9 and 0.3.12 records remain historical.

## Verification

The original extensions have NxTools production regressions for duration/default/pause/exit, pointer/keyboard copy-once, payload/result failures, stale generation and passive window lifecycle. Current 0.12.0 compiled results are recorded in the NxTools upgrade task. Tests use synthetic input/platform queues, not the real clipboard. Standalone full fork-workspace, physical/native/DPI/installed and user visual acceptance are separate and are not claimed here.
