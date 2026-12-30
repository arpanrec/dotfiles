# bw-import-ssh

Pulls SSH private keys interactively from a Bitwarden vault and writes them to `~/.ssh/`. For each key, it supports overwrite protection, passphrase removal, public key generation, and PPK conversion (requires `puttygen`).

**Prerequisites:** `bw`, `jq`

## Configured Keys

| Bitwarden Item        | Target File             |
| --------------------- | ----------------------- |
| `GitHub - arpanrec`   | `~/.ssh/github.com`     |
| `OPENSSH ID_ECDSA`    | `~/.ssh/id_ecdsa`       |
| `GitLab - arpanrec`   | `~/.ssh/gitlab.com`     |
| `Linode - arpanrecme` | `~/.ssh/linode_ssh_key` |
| `Router - r1-tpla9v6` | `~/.ssh/r1-tpla9v6.key` |
| `Gitea - arpanrec`    | `~/.ssh/id_gitea`       |
