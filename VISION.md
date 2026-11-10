# cosmic-obs vision

A prototype of a ScreenCast portal extension for OBS and other multi-source
capture clients, with patches across the stack: `xdg-desktop-portal`,
xdg-desktop-portal-cosmic, xdg-desktop-portal-hyprland, libportal and OBS
Studio. It adds a human label to each capture request, a per-reason policy for
a restore token that cannot be honoured, and optional title-regex aliases for
rescuing a restored window. The users are OBS streamers and CI/kiosk operators
whose recorded capture sources must come back without an unattended picker
hanging the workflow.

## Problem

OBS creates several concurrent portal sessions - game capture, camera, browser -
and every portal dialog looks identical, so the operator guesses which source
they are approving. Separately, OBS persists restore tokens; when a monitor,
window or permission entry disappears the portal silently falls back to a
picker. On a headless, kiosk or CI machine nobody clicks it, and the recording
never starts.

## Principles

- Extend existing portal options, do not invent lifecycle. The new keys ride on
  `SelectSources()` beside `persist_mode` and `restore_token`, and the response
  reuses the existing `Request::Response` signal.
- Backward compatible by default. All defaults preserve current behaviour
  (`default_action = prompt`), and the interface version is bumped from 5 to 6
  so callers must check `Version >= 6` before sending new keys.
- Failure is typed, not silent. `restore_policy` maps standardized reasons
  (`token_not_found`, `permission_revoked`, `token_consumed`,
  `source_unavailable`) to prompt/skip/error, and `restore_failure` reports the
  reason, action and whether the token should be discarded.
- Untrusted text at every layer. `source_label` is plain text, never markup:
  the generic portal and libportal reject labels over 256 bytes, COSMIC and XDPH
  strip C0/DEL/bidi controls and truncate at 256 bytes on a UTF-8 boundary,
  pickers own final escaping.
- Confidentiality beats convenience. An application-supplied regex must not
  redirect an old token to another app's window: `same_app` aliases rescue
  silently, `any_app` matches require re-consent through the picker.
- Regexes are bounded. COSMIC rejects empty or >1024-byte patterns and compiles
  with memory limits (2 MiB size, 1 MiB DFA); malformed rules are ignored with
  warnings rather than failing the whole request.
- The split is documented, not hidden. The design note names the two
  restore-failure layers - generic portal "token did not resolve" versus COSMIC
  "token resolved but the window is gone" - and the weak spots that follow.

## Scope

- A NixOS module exposing per-component toggles under
  `services.screencast-portal-rfc.components`, defaulting to enabled so
  downstream systems can disable unused patched packages.
- Patches for the generic portal, COSMIC, Hyprland, libportal and OBS Studio,
  plus patch-convention and restore-alias documentation.
- `screencast-portal-mock`: an isolated D-Bus test crate for version
  negotiation, backward compatibility, per-reason policy, labels, stale tokens,
  failure lifecycle, concurrency and rescue scenarios.
- CI gating for the patch checks.

## Non-goals

- Standardizing the protocol now. This is a prototype and design note for a
  portal v6 proposal; package toggles exist so hosts can stay on unpatched
  upstream packages.
- Automatic client-side retry. A caller retries explicitly; COSMIC pushes a
  late response instead of making OBS poll.
- Treating `source_label` as an identifier or trusting it as markup.
- Unattended cross-application restore; that path always re-consents.

## Direction

The design note is consolidated and dated, with an explicit weaknesses section
still open (the two restore-failure layers and the label trust boundary). Recent
history is patch upkeep - CURSOR_MODE_HIDDEN renamed to CURSOR_MODE_EMBEDDED in
the patch context, screencast rescue hardening, sanitized XDPH labels - plus
build and CI maintenance.

## Place in the fleet

Canix consumes it as the `screencast-portal-rfc` flake input:
`root/modules/desktop/cosmic.nix` enables the module on COSMIC desktops, and
`root/hosts/atlas/features/desktop.nix` sets `usePatched = false` to keep Atlas
on unpatched upstream packages while the RFC is disabled. Canix's input follows
the fleet's nixpkgs pin, so the patched packages are built against the nixpkgs
Canix consumes.
