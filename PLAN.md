# PLAN: Public repo + install experience (outline)

## Goals
- Publish a clean, public GitHub repo with no secrets.
- Provide a simple install flow (single command or package manager).
- Keep configuration in a standard location and document it clearly.

## Repo structure
- `vrisingctl` (main script)
- `vrisingctl-docs/` (user docs)
- `install/` (future installer scripts and release assets)
- `.gitignore` (ignore `inbox/`, caches, env files, logs)

## Release + distribution
1. **Tagged releases**
   - Tag releases like `v0.1.0` and attach release assets (e.g., `vrisingctl-0.1.0.tar.gz`).
   - Provide a checksum file or rely on GitHub’s release asset digests.

2. **Integrity verification**
   - Recommend users verify downloaded assets (either via checksums or `gh release verify-asset`).

3. **Install options**
   - **One‑liner** installer (future):
     - Downloads release asset.
     - Verifies checksum/digest.
     - Installs to `/usr/local/bin/vrisingctl`.
   - **Homebrew tap** (optional):
     - Publish a Homebrew tap so users can `brew install user/repo/vrisingctl`.
   - **Manual install**:
     - `gh release download` + copy to `/usr/local/bin`.

## Configuration defaults
- Keep config in a standard location, e.g. `/etc/vrisingctl.env` for system‑wide, or user‑level config in `~/.config/vrisingctl/`.
- Provide `vrisingctl set-*` commands to modify config without manual edits.

## Future polish
- Add `vrisingctl --version`.
- Add `vrisingctl uninstall`.
- Add CI workflow for linting and release packaging.
- Add “install” section in docs with all options.

## Installer scope (future)
- Install SteamCMD if missing.
- Install/update V Rising Dedicated Server files (Windows build) via SteamCMD.
- Set up `vrising.service` and enable it.
