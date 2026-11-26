# Test results (partial)
Env: Win11, release build run directly (`KuroCat.exe`), 15 s after launch.
- A01 launch: PASS (window "Desk Buddy", no admin).
- A14 local-only: PASS for 15 s sample. No listening sockets, no external connections from app or WebView children. Earlier build: MCP listener on 127.0.0.1:27420 ran despite `mcpEnabled:false` and a transient WebView HTTPS connection to 74.226.64.245:443 was seen (destination unidentified; not seen after rebuild; cause unknown). Fix: MCP bind gated on setting.
- A11 settings persist: file `%APPDATA%\desk-buddy\settings.json` created; restart/reset not tested.
- A02-A10, A12, A13, A15: NOT TESTED (need hands-on mouse/keyboard use).
Installer SHA-256 (unsigned):
- nsis 513aa520f0dfffb8a7880a97dd2d24ec5cbf524001f4940fc6106c64390b098d
- msi  c48d9f1f7edc176bc97fd94fcfade1f17f7a1980383262aef0cfd794977b4a61
