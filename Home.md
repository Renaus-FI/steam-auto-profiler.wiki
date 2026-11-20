# Steam Auto-Profiler Wiki

Quick navigation hub for **Steam Auto-Profiler** (`v1.0.1`), a pre-launch heuristic game classifier and `PROTON_ADD_CONFIG` / `STEAM_COMPAT_CONFIG` orchestrator for Steam and Proton on Linux.

## Documentation & Guides
- **Overview & Quick Start**: [README.md](../blob/main/README.md)
- **Full User Guide (English)**: [docs/USER_GUIDE.md](../blob/main/docs/USER_GUIDE.md)
- **Global Translations (`es`, `de`, `fr`, `pt`, `ja`, `ko`, `zh-CN`, `pl`)**: [docs/i18n/global/](../tree/main/docs/i18n/global)
- **CIS / СНГ Translations (`ru`, `uk`, `be`, `kk`, `uz`, `hy`, `az`, `ky`, `tg`)**: [docs/i18n/cis/](../tree/main/docs/i18n/cis)
- **Architecture Proposal**: [docs/ARCHITECTURE.md](../blob/main/docs/ARCHITECTURE.md)

## Everyday Commands
- **Audit host readiness**: `steam-auto-run --doctor`
- **Inspect a game without launching**: `steam-auto-run --inspect <APPID>`
- **Preview or clean Steam launch options (close Steam first)**: `steam-auto-sync --report` / `steam-auto-sync --sanitize --dry-run`
- **Use with Lutris / Heroic / `umu-launcher`**: set `steam-auto-run` as command prefix and pass `GAMEID=umu-<appid>`

## Testing & Feedback
- Primarily tested on **CachyOS + AMD + KDE Plasma 6 Wayland** alongside automated unit tests and `ShellCheck` in CI.
- Code and documentation were written with AI assistance based on practical Linux gaming workflows.
- If you test on **NVIDIA**, **Intel**, **GNOME**, **Hyprland/Sway**, or **Steam Deck / Gamescope**, please share logs (`steam-auto-run --last-log` and `--doctor`) via GitHub Issues.