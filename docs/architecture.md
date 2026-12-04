# Lab architecture

Status: **planned** (build week of Dec 14). This page is updated as each part goes live.

## Nodes

| Node | Role | Reachable from |
|---|---|---|
| Laptop | Admin workstation, Tailscale client, runs the tools | — |
| Oracle Cloud Always Free VM (Ubuntu, ARM) | Wazuh manager, indexer and dashboard; Nginx reverse proxy with TLS on :443 | Tailnet only |
| Windows VM (local) | Endpoint: Sysmon + Wazuh agent | Tailnet only |
| Internet | GitHub, public threat-intel feeds | Outbound only |

## Access design

- **VPN:** Tailscale (WireGuard mesh). Every lab node gets a tailnet address; SSH, the
  dashboard and agent traffic (1514/1515) only travel over the tailnet.
- **Zero public inbound ports:** the cloud VM's security list allows no inbound traffic from
  `0.0.0.0/0`. Tailscale connects outbound, so nothing needs to be opened.
- **Reverse proxy:** Nginx terminates TLS and proxies to the Wazuh dashboard on localhost.
  It listens on the tailnet interface only.
- **Identity:** two-factor authentication on GitHub, the cloud console and email. Secrets live
  in a password manager, never in files or git.

## Controls checklist

| Control | Status |
|---|---|
| Secret scanning + push protection on all repos | ✅ Dec 4 |
| Dependabot alerts on all repos | ✅ Dec 4 |
| 2FA on GitHub, cloud console, email | ⏳ |
| Tailscale tailnet, zero public ports | ⏳ |
| Nginx TLS proxy in front of the SIEM | ⏳ |
| Encrypted backups of lab configs | ⏳ |

## Threats this design addresses

| Threat | Control |
|---|---|
| Internet scanning and brute force against SSH or the dashboard | No public ports; tailnet-only access |
| Leaked API keys in a public repo | `.gitignore` for secrets, secret scanning, push protection |
| Vulnerable dependencies in the tools | Dependabot alerts and update PRs |
| Account takeover of GitHub or the cloud console | 2FA, password manager |
