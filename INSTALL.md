# Buff HUD 1.1.2

Windows x64; D2RLoader 1.4.1-beta / Plugin ABI 5.

Close the game and loader, then copy both `d2rl-buff-panel.dll` and `d2rl-buff-panel.mpq` into `mods/<mod-name>/d2rloader/plugins/`. Install the pair in one plugin scope only. Preserve existing TOML settings and mod-side table/layout overrides.

The companion contains the panel layout and default buff whitelist. The loader compiles its custom table at load time; recipients do not need a compiler or `-txt`. Keep the included license notices.

Use `buff-panel status` to inspect the production status. Check real temporary buffs and their expiration timers during gameplay.
