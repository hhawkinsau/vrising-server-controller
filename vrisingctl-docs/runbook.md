# Server runbook (local instance)

Date: 2026-02-25

## Status
- Windows dedicated server build installed via SteamCMD into `/home/steam/vrising` (AppID `1829350`).
- Wine prefix: `/home/steam/.wine-vrising`.
- Data path: `/srv/vrising` (Settings, Saves, Logs).
- Service: `vrising.service` (systemd) with auto-restart.
- Control script: `/home/hudson/vrising/vrisingctl`.
- The game service runs as user `steam`. `vrisingctl` uses `sudo` but fixes ownership on saves to `steam:steam`.
- Instance data directory: `/srv/vrising`.

## Start/Stop/Logs

```bash
vrisingctl status
vrisingctl restart
vrisingctl logs
vrisingctl logfile
```

## Update server files

```bash
vrisingctl update
```

## Config

```bash
vrisingctl set-host \
  --name "My Server" \
  --description "My V Rising" \
  --password "secret" \
  --port 28115 \
  --query-port 28116 \
  --save-name "world1" \
  --list-on-steam false \
  --list-on-eos false
```

Edit directly:

```bash
vrisingctl edit-host
vrisingctl edit-game
```

## Save import

```bash
vrisingctl inspect-zip /home/hudson/vrising/inbox/example_my_own_vrising.zip
vrisingctl import-save-from-zip /home/hudson/vrising/inbox/example_my_own_vrising.zip "CloudSaves/<steamid>/v3/<saveid>"
```

Or:

```bash
vrisingctl inspect-path /path/to/VRising
vrisingctl import-save /path/to/VRising
```

## Paths
- Server host settings: `/srv/vrising/Settings/ServerHostSettings.json`
- Game settings: `/srv/vrising/Settings/ServerGameSettings.json`
- Saves: `/srv/vrising/Saves/`

## Things not changed
- UFW rules (left untouched).
