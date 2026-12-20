---
name: sync-h5-static-themes
description: Sync and update H5 Wallpapers · 4K 静帧主题包 (21 Themes) directly from GitHub (`ricedebucat-glitch/h5-wallpapers-agy-themes-static`). Trigger when the user asks to update, sync, or list themes from this pack.
---

# Sync H5 Wallpapers · 4K 静帧主题包 (21 Themes)

Pull the latest release from `https://github.com/ricedebucat-glitch/h5-wallpapers-agy-themes-static` and overwrite the local plugin folder (`~/.gemini/config/plugins/h5-wallpapers-static`) in place without deleting the folder (to avoid Windows file locks while Antigravity is running).

1. Download or `git pull` `https://github.com/ricedebucat-glitch/h5-wallpapers-agy-themes-static`.
2. Copy `plugin.json`, `themes/`, `assets/`, and `skills/` into `~/.gemini/config/plugins/h5-wallpapers-static` with overwrite enabled.
3. Remind the user to switch themes or re-click **Apply** in Plugins Manager (`customization://h5-wallpapers-static`) to reload immediately.
