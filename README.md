# Ubuntu 24.04 VPS Hardening & Security Baseline

Manual security hardening and live verification on a fresh Ubuntu Server 24.04 LTS cloud VM (Azure `Standard_B1s`), documenting automated SSH brute-force activity immediately after boot and the layered defenses applied to lock it down.

## The Problem
Less than 2 minutes after booting on a public IPv4 address, automated bots began probing port `22` with username guesses (`root`, `steam`, `minecraft`, `superadmin`, `tg`). Leaving default SSH and firewall settings exposed creates unnecessary attack surface and log noise.

## Security Controls Applied
* **SSH Hardening (`/etc/ssh/sshd_config.d/99-hardening.conf`):**
  * Disabled root login (`PermitRootLogin no`)
  * Enforced ED25519 key-only authentication (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`)
  * Disabled X11 forwarding (`X11Forwarding no`) and capped auth attempts (`MaxAuthTries 3`)
* **Host Firewall (`ufw`):**
  * Set default-deny incoming (`ufw default deny incoming`) and default-allow outgoing
  * Explicitly allowed `OpenSSH` before enabling
* **Intrusion Prevention (`fail2ban`):**
  * Configured `/etc/fail2ban/jail.d/sshd.local` using `backend = systemd` (required on Ubuntu 24.04 where SSH logs to `journald`)
  * Set `maxretry = 3`, `findtime = 10m`, `bantime = 1h`
* **Automated Security Patches:** Enabled `unattended-upgrades` for ongoing OS security updates

## Before vs. After Verification

### Before (Fresh Boot)
```text
Dec 13 09:50:46 practiceVPS sshd[917]: Server listening on 0.0.0.0 port 22.
Dec 13 09:52:44 practiceVPS sshd[1151]: Invalid user _ from 107.170.47.40 port 37628
Dec 10 17:15:02 practiceVPS sshd[1609]: Invalid user minecraft from 43.128.3.201 port 56382
Dec 10 17:16:34 practiceVPS sshd[1614]: Connection closed by authenticating user root 170.106.168.228 port 44632 [preauth]
```
### After (Hardened State)
* **UFW:** `Status: active` — default `deny (incoming)`, `allow (outgoing)`, only SSH permitted
* **Fail2ban:** `sshd` jail active via `systemd` backend, tracking and banning repeat offenders
* **SSH:** Password prompts rejected; key-based non-root login verified

See [`LOG.md`](./LOG.md) for full terminal outputs (`ss -tulpn`, `ufw status verbose`, `fail2ban-client status sshd`) and [`screenshots/`](./screenshots/) for terminal captures.

## Roadmap
* [x] Baseline log capture & manual hardening on Ubuntu 24.04 LTS
* [x] UFW + Fail2ban (`systemd` backend) + Azure NSG verification
* [ ] Convert manual checklist into an idempotent Bash setup script
