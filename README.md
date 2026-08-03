# Wreckfest 2 Dedicated Server

[![WindowsGSH](.github/assets/windowsgsh-badge.svg)](https://windowsgsh.com)
[![Status](https://img.shields.io/badge/status-needs_live_test-F59E0B)](#status)
[![Module version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FWindowsGSH%2FWindowsGSH.Wreckfest2%2Fmain%2FWreckfest2.mod%2Fmodule.json&query=%24.version&prefix=v&label=module&color=F0B323)](Wreckfest2.mod/module.json)
[![Requires WindowsGSH](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FWindowsGSH%2FWindowsGSH.Wreckfest2%2Fmain%2FWreckfest2.mod%2Fmodule.json%3Fbadge%3Dminimum&query=%24.minimumWindowsGshVersion&prefix=v&label=requires%20WindowsGSH&color=2563EB)](Wreckfest2.mod/module.json)
[![Licence](https://img.shields.io/badge/licence-MIT-64748B)](LICENSE.md)

This module installs, launches, monitors, and backs up [Wreckfest 2](https://wreckfest2.thqnordic.com/) dedicated servers.

## Status

**NEEDS LIVE TEST.** Current Steam identity, executable, config generation, and launch arguments pass static host validation. The dedicated server tool remains Early Access, and end-to-end behavior requires a current live server.

## Installation

WindowsGSH installs anonymous SteamCMD app `3519390` (the dedicated-server tool is currently available anonymously) and launches `Wreckfest2.exe` directly.

## Configuration

Before every launch, WindowsGSH writes the configured server name, description, and game port into `server-data/server_config.scnf`, a JSON document under the `net server config` array. Existing keys and the rest of the file are preserved; only `name`, `description`, and `game port` are overwritten. The server is started with `--server --save-dir=server-data`.

## Networking

| Purpose | Default | Protocol | Exposure |
| --- | ---: | --- | --- |
| Game traffic | `40050` | UDP | Public; firewall/UPnP eligible |

## Query, console, and administration

WindowsGSH reports supervised process state. RCON and remote administration are not advertised until implemented and verified.

## Files and backups

- Executable: `Wreckfest2.exe`
- Configuration and saves: `server-data/server_config.scnf`
- Backup target: `server-data` directory (required)

## Known limitations

- The dedicated server tool is Early Access; its `server_config.scnf` schema may change without notice.
- RCON is not implemented.
- Only server name, description, and game port are managed by WindowsGSH; other `server_config.scnf` fields must be edited manually and are preserved as-is.

## Beta verification checklist

- [ ] Fresh-install/update app `3519390` and verify `Wreckfest2.exe`.
- [ ] Confirm `server_config.scnf` is created or merged correctly, preserving unrelated keys.
- [ ] Start, attach, restart WindowsGSH, stop, and confirm `server-data` integrity.
- [ ] Verify direct connection and player join on UDP `40050`.
- [ ] Test direct and WindowsGSM `serverfiles` imports using Copy and Adopt.
- [ ] Back up and restore `server-data`.

## Support

Report issues through the [issue tracker](https://github.com/WindowsGSH/WindowsGSH.Wreckfest2/issues) with sanitized version and log details. Never post credentials or private server files.

## Support development

If you like the work I do and would like to support continued WindowsGSH and module development, you can contribute here:

- [Ko-fi](https://ko-fi.com/shenniko)
- [PayPal](https://paypal.me/shenniko)

## Trust and source

Modules execute with WindowsGSH's Windows permissions. Review [`Wreckfest2Module.cs`](Wreckfest2.mod/Wreckfest2Module.cs), [`module.json`](Wreckfest2.mod/module.json), and [SECURITY.md](SECURITY.md) before installing. Obtain Wreckfest 2 server files only through the official Steam app `3519390`.
