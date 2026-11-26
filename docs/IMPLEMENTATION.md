# Implementation (partial)
Changes in `src/catEngine.ts`: public `mouseTravelScale` (default 1.5, was 1.0 implicit) and `mouseHoldMs` (default 3000, was 2200). Not yet exposed in settings UI.
`src/main.ts`: default `showKeyBubbles` false (calm default).
Not done: Rust toolchain, runtime verification, privacy audit, updater/MCP disable, identity rename, new skin, installer.

## Privacy / network (code review only, not runtime-verified)
- Global hook in `src-tauri/src/input_hook.rs` emits `kuro-input` to the local webview only. During password privacy it emits a content-less pulse (see comment at ~line 496); `catEngine.onKeyDown` returns early in privacyMode.
- No code found that persists typed keys. Frontend `src/` not fully audited for network calls.
- Disabled: background update checker (`lib.rs`), `check_for_update` / `install_update` / `open_release_page` commands now inert.
- MCP server default off (`config.rs`); OBS already off. Both bind 127.0.0.1 only.
- Identity: productName/identifier `Desk Buddy` / `com.deskbuddy.pet`, data dir `%APPDATA%\desk-buddy`, autostart value `DeskBuddy`. Binary name still `KuroCat` (internal references). Original icon unchanged.
- Not done: settings UI for mouse travel/hold, original skin art, tests, build, installer (Rust not installed).

## MCP hardening (enabled by default in this build)
- Listener 127.0.0.1:27420 only. Requests with any `Origin` header or non-loopback `Host` get 403 (blocks websites and DNS rebinding). CORS headers removed.
- `update_settings` over MCP can no longer change autostart, OBS enable/port/hide, or the password guard.
- Still exposed to local processes: skin edit/delete, agent status, trigger_action, other settings. Any local program can call it; no auth token.
