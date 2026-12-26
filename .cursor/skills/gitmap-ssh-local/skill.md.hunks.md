# AI Merge Hunk Packet: `skill.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ - `gitmap clone|cfr|cfrp <url|ssh-url> --pssh "<ssh-email>"`: Provisions/reuses an isolated key in `~/.ssh/gitmap-pssh/<hostAlias>/id_ed25519`, writes the `Host <hostAlias>` stanza to `~/.ssh/config`, registers a write Deploy Key when authenticated, clones with `core.sshCommand` + `user.email`, and synchronizes GitHub Desktop (`gitmap gd sync-ssh`).
```
