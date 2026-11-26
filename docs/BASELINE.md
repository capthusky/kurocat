# Baseline
- Upstream: https://github.com/qianyiai/kurocat @ ed68be6802bec1ea8994a85b93642a55a7bf7c43 (v5.1.2)
- Env: Windows 11 Pro 10.0.26200, Node v24.22.3, npm 11.13.0, git 2.53.0
- Rust/cargo: NOT installed. `cargo check` / `tauri:dev` / `tauri:build` NOT run.
- `npm ci`: OK (0 vulnerabilities). `npm run build` (tsc + vite): OK.
- Runtime tests A01-A15: NOT TESTED (no Tauri runtime).
- Finding: upstream already moves mini mouse with cursor (`onGlobalMouseMove` -> `mouseTargetOffsetX/Y` -> `updatePaw` mouse mode targets `mouseBase+offset`). Paw derives from mouse transform. Retained.
- Gap leads: travel small (20x18 px total), hold 2200 ms.
