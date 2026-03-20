# 🔒 VPS Hardening — Zero-Trust Setup

A Claude Code skill that hardens any Ubuntu VPS from zero to production-secure in minutes.

**Philosophy:** A VPS is like your laptop connected to 8 billion people. Never expose it directly to the internet.

## What it does

Run `/harden-vps` in Claude Code and it will:

1. **Audit** your VPS — ports, services, Docker, SSH, firewall
2. **Show you the risks** — what's exposed and why it's a problem
3. **Fix everything step by step** — pausing for your confirmation at every critical point

### Security stack installed

| Component | What it does |
|---|---|
| **Tailscale** | Mesh VPN — SSH only accessible through your private network |
| **UFW** | Firewall — deny all incoming, allow only 80/443 (web) and Tailscale |
| **SSH hardening** | Port 2222, key-only auth, no root login, Tailscale-only |
| **Fail2Ban** | Auto-ban after 3 failed SSH attempts |
| **Kernel hardening** | SYN flood protection, anti-spoofing, anti-redirect |
| **Unattended upgrades** | Daily security patches, auto-reboot at 4 AM |
| **rkhunter** | Daily rootkit scans |
| **security-check** | One-command security status overview |

### Before & After

| | Before | After |
|---|---|---|
| SSH | Port 22, open to the world, root + password | Port 2222, Tailscale only, admin + key only |
| Firewall | 0 rules, everything open | deny all, only 80/443 + Tailscale |
| Docker ports | 0.0.0.0 (exposed) | 127.0.0.1 (local only) |
| Monitoring | Nothing | Fail2Ban + rkhunter + logwatch |
| Updates | Manual | Automatic daily security patches |

## Install

```bash
# In Claude Code on your VPS:
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/harden-vps.md https://raw.githubusercontent.com/jaimeokhuysen/vps-hardening/main/SKILL.md
```

Or clone:
```bash
git clone https://github.com/jaimeokhuysen/vps-hardening.git
cp vps-hardening/SKILL.md ~/.claude/commands/harden-vps.md
```

## Usage

```
claude
/harden-vps
```

Follow the prompts. The skill pauses at every critical step — never locks you out.

## Requirements

- Ubuntu 22.04 or 24.04 VPS
- SSH root access
- Tailscale installed on your local PC ([download](https://tailscale.com/download))
- Access to your provider's emergency console (VNC / Browser Terminal)
- Claude Code installed on the VPS

## Works with

Tested on: **Hostinger, Hetzner, DigitalOcean**

Should work on any Ubuntu VPS provider with console access.

## Lessons learned the hard way

These are baked into the skill so you don't have to learn them yourself:

- **Ubuntu 24.04 uses ssh.socket** (socket activation) which ignores `Port` and `ListenAddress` in sshd_config. The skill disables it.
- **Docker bypasses UFW completely.** Publishing a port with Docker exposes it to the internet even if UFW blocks it. The only fix is binding to `127.0.0.1` in your compose file.
- **Traefik with `network_mode: host`** accesses backends via localhost — binding ports to `127.0.0.1` doesn't break routing.
- **The `admin` group can pre-exist** on Ubuntu, causing `useradd` to fail. The skill handles this.
- **Always use `DEBIAN_FRONTEND=noninteractive`** for apt in scripts, or it hangs waiting for input.

## Optional: Cloudflare lockdown (Phase 2)

If your DNS goes through Cloudflare proxy (orange cloud), you can further restrict ports 80/443 to only accept traffic from Cloudflare IPs. This is not included in the skill because it requires DNS migration first.

## License

MIT
