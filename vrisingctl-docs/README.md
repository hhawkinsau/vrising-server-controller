# vrisingctl

CLI helper for managing a V Rising dedicated server (Wine) and importing saves.

## Quick start

```bash
vrisingctl
```

Or run specific commands:

```bash
vrisingctl status
vrisingctl update
vrisingctl inspect-zip /home/hudson/vrising/inbox/example_my_own_vrising.zip
```

## Save import workflow (zip or folder)

1. Put uploads in `/home/hudson/vrising/inbox/` (Tailscale scp works).
2. Inspect first:

```bash
vrisingctl inspect-zip /home/hudson/vrising/inbox/example_my_own_vrising.zip
vrisingctl inspect-path /path/to/VRising
```

3. Import:

```bash
vrisingctl import-save-from-zip /home/hudson/vrising/inbox/example_my_own_vrising.zip "CloudSaves/<steamid>/v3/<saveid>"
```

If a friend sends a **folder** (not zipped), use:

```bash
vrisingctl import-save /path/to/VRising
```

## SteamID display names

`inspect-zip` and `pick-save` can show Steam persona names for Cloud saves if a Steam Web API key is set.

Set it for most users:

```bash
sudo vrisingctl set-steam-api-key YOUR_KEY
```

Or via environment:

```bash
VRISINGCTL_STEAM_API_KEY=YOUR_KEY
```

Advanced: `pass://` secret references are supported if you already use a compatible CLI that can resolve them. This is optional and not required for normal use.

```bash
vrisingctl set-steam-api-ref 'pass://Default/Steam API Key/password'
```

Cached IDs are stored at `/home/hudson/vrising/vrisingctl_data/steamid_cache.json`.

## Files

- Script: `/home/hudson/vrising/vrisingctl`
- Data: `/home/hudson/vrising/vrisingctl_data/`
- Service unit: `/etc/systemd/system/vrising.service`
- Local runbook: `vrisingctl-docs/runbook.md`

## Notes
- The V Rising service runs as user `steam`.
- `vrisingctl` uses sudo, then fixes save ownership to `steam:steam`.
- This repo ignores `inbox/` and `vrisingctl_data/`.
