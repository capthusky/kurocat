# Desk Buddy guide

A small cat that sits at a tiny desk on top of your screen. It types when you type and moves its own mouse when you move yours.

## Install
1. Run `Desk Buddy_5.1.2_x64-setup.exe` (from `src-tauri/target/release/bundle/nsis/` after a build, or a Release if one is published).
2. Windows SmartScreen will warn because the installer is **not signed**. Choose More info, then Run anyway, only if you built it yourself or trust the source.
3. It installs per user, no admin needed. It does not replace stock KuroCat.

## Use
- The cat appears bottom-right, always on top. Drag it to move.
- Right-click the cat (or the tray icon) for settings. Tray icon = Desk Buddy.
- **Pet Scale**: size slider, 20-150%. Click the % to reset to 100%.
- **Hand stays on mouse**: seconds the paw stays on the mouse after you stop moving (0.5-6 s).
- **Mouse travel (2D)**: how far the little mouse moves. Only affects 2D mode.
- **2D / 3D**: switch the look. Hold times for keyboard-side paws are upstream defaults in 3D.
- **Frame rate**: 60 smooth or 30 eco.
- **Lock click-through**: lets clicks pass through the cat. Hold Alt to unlock.
- **Always on top**, **Start with Windows**, **Reset position** are in the System tab.

## Privacy
- The app reads global key and mouse events to animate. It does not store what you type.
- When it detects a password field the cat closes its eyes and hides keys. Detection is best-effort, not universal.
- No auto-update, no telemetry. Update check is disabled.
- Optional MCP server: lets local AI tools change the cat. Listens on `127.0.0.1:27420` only, rejects browser requests. Turn off in settings if you do not use it.
- Check yourself: PowerShell `Get-NetTCPConnection -OwningProcess (Get-Process KuroCat).Id`.

## Build from source
Needs Node 18+, Rust (MSVC) and Visual Studio Build Tools (C++).
```powershell
npm ci
npm run tauri:dev     # run
npm run tauri:build   # installers in src-tauri/target/release/bundle/
```

## Not tested / limits
Multi-monitor, 15-minute soak, installer uninstall, and password-field detection were not tested. Installer is unsigned.
