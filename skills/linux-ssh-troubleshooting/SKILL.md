---
name: linux-ssh-troubleshooting
description: Diagnose and fix why SSH or another service in a Linux host, VM, or LXC/Proxmox container does not accept connections, starting from evidence rather than guesses.
---

1. Reproduce with verbose output: `ssh -vvv -o BatchMode=yes user@host`, and note the exact failing stage (DNS, TCP connect, key exchange, auth, shell).
2. Walk the layers in order and fix each fault you find. There are usually several:
   - Network: `ip a`, `ip r`, `ping`, `ss -tlnp | grep :22`, the container's network config (Proxmox `pct config <id>`, `/etc/pve/lxc/<id>.conf`, `/etc/network/interfaces`), firewall (`iptables -S`, `nft list ruleset`, `pve-firewall`).
   - Service: `systemctl status ssh`, `journalctl -u ssh`, `sshd -t` (config syntax), `ListenAddress`, `Port`, socket activation, host keys present (`ssh-keygen -A`).
   - Auth: `PermitRootLogin`, `PubkeyAuthentication`, `AllowUsers`, `Match` blocks, also in `sshd_config.d/`. Ownership and modes: home and `~/.ssh` not group/world-writable, `~/.ssh` 700, `authorized_keys` 600 and owned by the user; correct key line; user shell valid and account not locked.
3. Fix the cause in persistent config, not a one-off command, so it survives restarts. Restart or reload the service after config edits, then re-test from the client side.
4. Change only what the evidence shows is broken. Don't disable the firewall, open password auth, or loosen permissions globally to make a test pass.
5. Finish with the real end-to-end command the task names, and re-run it after a service restart.
