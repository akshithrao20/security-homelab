# Security Home Lab

A $0 security lab and a set of small tools I'm building in public: detection, threat intel,
vulnerability prioritization and response automation. Each tool lives in its own repo with
tests and a README; this repo is the map.

I'm a cyber security engineer in Charlotte, NC (SOC/IR, threat intel, vulnerability
management, fraud/ATO, API security). Everything here is **personal lab work**, built on
free tiers and public data.

## Status

| Week of | Build | Status |
|---|---|---|
| Dec 7 | [Leak Watch](tools/leak-watch.md): check companies against public ransomware leak-site trackers | ✅ v0.1 built, 31 tests |
| Dec 14 | Free cloud SIEM: Oracle Cloud VM + Wazuh, Windows endpoint with Sysmon, behind a VPN | ⏳ planned |
| Dec 21 | Vuln Prioritizer: rank CVEs with CISA KEV + EPSS, not CVSS alone | ⏳ planned |
| Dec 28 | Splunk Free + Boss of the SOC dataset; Alert Triage Bot | ⏳ planned |
| Jan 4 | Phish Analyzer + Elastic Defend (free EDR) | ⏳ planned |
| Jan 11 | Detections-as-code + Atomic Red Team | ⏳ planned |

Nothing is marked done until it runs and has evidence (tests, screenshots, a write-up).

## Lab architecture (target)

Zero internet-facing ports: admin access, agent traffic and the SIEM dashboard all go over a
WireGuard tailnet. Details: [docs/architecture.md](docs/architecture.md).

```mermaid
flowchart LR
  subgraph tailnet["Tailnet (WireGuard / Tailscale)"]
    MAC["Laptop<br/>admin + tools"]
    WIN["Windows VM<br/>Sysmon + Wazuh agent"]
    subgraph VM["Oracle Cloud Always Free VM"]
      NGX["Nginx :443<br/>TLS reverse proxy"] --> DASH["Wazuh dashboard"]
      MGR["Wazuh manager :1514"] --> IDX["Wazuh indexer"]
      DASH --> IDX
    end
  end
  MAC -- "HTTPS, tailnet only" --> NGX
  MAC -- "SSH, tailnet only" --> VM
  WIN -- "agent events" --> MGR
  NET(("Internet")) -. "inbound: dropped" .-x VM
  MAC -- "outbound: git, public feeds" --> NET
```

## How I run this lab safely

- **No secrets in git.** `.env`, keys, `*.tfvars` and state files are ignored. GitHub secret
  scanning and push protection are on for every repo.
- **Dependencies watched.** Dependabot alerts and updates on every repo that has dependencies.
- **Public data only.** Tools read public APIs; nothing logs into forums or leak sites, and
  nothing is downloaded from them.
- **Attacks only on my own lab.** Atomic Red Team runs only on lab VMs I own.
- **Honest labels.** This is home-lab work, never presented as on-the-job experience.

## Repo map

```
docs/architecture.md   network, access and controls for the lab
tools/                 one page per tool, linking to its repo
SECURITY.md            how to report a problem
```
