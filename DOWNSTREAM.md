# Downstream notification extensions

This fork tracks stable upstream GPUI Kit v0.10.0 and preserves additive notification APIs used by NxTools. It is not an upstream release or a separate GPUI platform backend. Upstream history, dependency versions and licenses are retained; no Fast feature is enabled by the downstream extensions.

## Public API

### gpui-component
- `Notification::duration(self, duration: Duration) -> Self`: snapshots an optional in-app timeout into the original ToastManager at admission. Unconfigured callers retain five seconds; `autohide(false)` remains persistent; OS delivery remains platform-owned.
- `Notification::header_action(self, action: impl Fn(&mut Self, &mut Window, &mut Context<Self>) -> AnyElement + 'static) -> Self`: optional compact action immediately before original Close. It shares hover visibility, stays visible while either header control has keyboard focus, is omitted during exit, and does not change automatic dismissal. Callers retain action state and stop click propagation when appropriate.

## Provenance and boundaries

- Stable v0.10.0 maps to upstream commit `f697c3133d55c64fa8a5b67926147fb3dadd276d`. The stable tag is merged normally with downstream main `edffc53bf292487a26039a3db435c3d1482770de`; original upstream and downstream histories remain ancestors.
- Duration and header-action extensions retain their separate original commits. The only downstream component implementation delta is `crates/component/src/notification.rs`.
- Upstream 0.10.0 logical spacing/insets, Close accessible name and `fully_visible_bounds().size` correction are preserved.
- Clipboard business logic is absent. Applications choose payload, platform write/result handling, localization and content reservation; this component only exposes the generic header slot. No global shortcut, extra display timer or clipboard transport is introduced.
- NxTools dependency resolution remains independent: published 0.10.0 crates plus local path patches, not this fork's main branch. The pinned application Markdown editor is not part of this fork.

## Related external Windows patch

NxTools carries a separate patch to crates.io `gpui-pre-windows = 0.3.12`: WM_MOUSEACTIVATE reads live GWL_EXSTYLE, returns MA_NOACTIVATE for WS_EX_NOACTIVATE and otherwise MA_ACTIVATE. This GPUI/Zed adapter is not embedded or activated here. Its immutable release identity and reproducible replacement are archived under `downstream/external/`; the earlier 0.3.9 record remains historical.

## Verification

The original extensions have NxTools production regressions for duration/default/pause/exit, pointer/keyboard copy-once, payload/result failures, stale generation and passive window lifecycle. Current 0.10.0 compiled results are recorded in the NxTools upgrade task. Tests use synthetic input/platform queues, not the real clipboard. Standalone full fork-workspace, physical/native/DPI/installed and user visual acceptance are separate and are not claimed here.
