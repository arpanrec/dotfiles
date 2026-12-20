# [Install Bitwarden Desktop](https://bitwarden.com/download/#downloads-desktop)

Downloads the latest Bitwarden Desktop AppImage. Because `bitwarden/clients` is a monorepo with mixed release types, the script searches the most recent 100 GitHub releases for the newest stable `desktop-v*` tag that has an AppImage for the chosen build. Each desktop release ships two AppImages: `bit-` is the standard Bitwarden build and `oss-` is the open-source-only build. The script takes the file name, download URL and SHA-256 digest from the release asset, verifies the download against that digest, and writes a desktop entry with Wayland and Ozone platform flags.

**Supported architectures:** `x86_64`

## Environment Variables

| Variable                           | Default       | Description                                                             |
| ---------------------------------- | ------------- | ----------------------------------------------------------------------- |
| `BITWARDEN_DESKTOP_LATEST_VERSION` | auto-detected | Bitwarden Desktop version to install (e.g. `2026.11.2`)                 |
| `BITWARDEN_DESKTOP_VARIANT`        | `bit`         | AppImage build to install: `bit` (standard) or `oss` (open-source only) |

## Usage

```bash
bash <(curl -sSL --connect-timeout 10 --max-time 10 \
    https://raw.githubusercontent.com/arpanrec/dotfiles/refs/heads/main/install-bitwarden-desktop)
```
