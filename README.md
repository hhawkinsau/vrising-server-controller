# vrisingctl (beta)

`vrisingctl` is a CLI for running and maintaining a V Rising dedicated server on Linux (Wine). It focuses on easy updates, save imports, and safe configuration.

## Features
- Start/stop/restart the server via systemd
- Update server files via SteamCMD
- Import saves from zip or folders (auto‑detect)
- Inspect and compare saves (last used, autosave count, rules)
- Interactive menu with arrow‑key navigation

## Install (manual)

```bash
sudo ln -sf /path/to/vrisingctl /usr/local/bin/vrisingctl
```

### Optional: run without sudo (safe, service-only)

This allows your user to control **only** `vrising.service` without sudo. It does **not** grant broad root access.

1. Create a polkit rule (service‑only):

```bash
sudo tee /etc/polkit-1/rules.d/10-vrising.rules >/dev/null <<'RULE'
polkit.addRule(function(action, subject) {
  if (action.id == "org.freedesktop.systemd1.manage-units" &&
      action.lookup("unit") == "vrising.service" &&
      subject.isInGroup("sudo")) {
    return polkit.Result.YES;
  }
});
RULE
```

2. Add a sudoers rule that only allows systemctl for this service:

```bash
sudo tee /etc/sudoers.d/vrising-service >/dev/null <<'RULE'
%sudo ALL=(root) NOPASSWD: /bin/systemctl start vrising.service, /bin/systemctl stop vrising.service, /bin/systemctl restart vrising.service, /bin/systemctl status vrising.service
RULE
sudo chmod 0440 /etc/sudoers.d/vrising-service
```

This keeps permissions **as narrow as possible**.

## Usage

```bash
vrisingctl
```

Or:

```bash
vrisingctl status
vrisingctl update
vrisingctl inspect-zip /path/to/save.zip
```

## Configuration

Set a Steam Web API key to display Steam persona names for Cloud saves:

```bash
sudo vrisingctl set-steam-api-key YOUR_KEY
```

You can also provide the key via environment variable:

```bash
VRISINGCTL_STEAM_API_KEY=YOUR_KEY
```

## Docs

- `vrisingctl-docs/README.md`
- `PLAN.md`

## License

GPL-3.0-only. See `LICENSE`.
