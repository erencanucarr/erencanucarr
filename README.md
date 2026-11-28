<div align="center">

# Eren Can

**System & Platform Engineer** · open-source tinkerer · Ankara, Turkey

*think simple and do it.*

[![Website](https://img.shields.io/badge/erencan.me-1a1b26?style=flat-square&logo=googlechrome&logoColor=white)](https://erencan.me)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-1a1b26?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/erencanucar)
[![Email](https://img.shields.io/badge/hi@erencan.me-1a1b26?style=flat-square&logo=maildotru&logoColor=white)](mailto:hi@erencan.me)
[![RSS](https://img.shields.io/badge/RSS-1a1b26?style=flat-square&logo=rss&logoColor=white)](https://erencan.me/index.xml)

</div>

---

```console
$ whoami
eren can, system & platform engineer @ LocalUS (since aug 2026)

$ cat interests.txt
privacy · open source · distributed systems · self-hosting · automation

$ echo $MOTTO
think simple and do it.
```

I keep servers, mail gateways and networks running, and when I catch myself doing the same task twice, I turn it into a tool. Most of those tools end up here as open source on GitHub. I write about the problems behind them at **[erencan.me](https://erencan.me)**.

## 🛠️ Things I've built

| Project | What it does | Stack |
| --- | --- | --- |
| **[Prune](https://github.com/erencanucarr/prune)** | Strips tracking parameters from links before they leave your browser. A Manifest V3 successor to ClearURLs, with [self-hosted rules](https://github.com/erencanucarr/prune-rules). | JS · Python |
| **[WHOIZ](https://whoiz.tr)** | A WHOIS system. Query everything. | Web |
| **[HellSync](https://github.com/erencanucarr/Hell-Sync)** | Self-hosted bookmark & history sync for Chromium browsers: your server, your data, with backups. | JS · PHP |
| **[IPAM](https://github.com/erencanucarr/ipam)** | A modern, secure and lightweight IP address management system. | PHP |
| **[Ramnesia](https://github.com/erencanucarr/ramnesia)** | Chrome extension that puts idle tabs to sleep on your rules (per-site timers, locks, RAM-pressure mode) and shows how much memory you got back. | JS |
| **[DNSRator](https://github.com/erencanucarr/dnsrator)** | DNS lookup extension for Chrome ([Firefox build](https://github.com/erencanucarr/dnsrator-firefox)). | JS |
| **[Server IP](https://github.com/erencanucarr/serverip)** | Chrome extension that shows the server IP (or your alias for it) of the site you are on. | JS |
| **[converter](https://github.com/erencanucarr/converter)** | CSV ⇄ JSON ⇄ XML conversion in Go, standard library only. | Go |
| **[goQR](https://github.com/erencanucarr/goQR)** | QR code generator written in Go. | Go |
| **[logsys](https://github.com/erencanucarr/logsys)** | A small logging system for Node.js. | JS |

## 🧩 Obsidian Plugins

My notes are where my runbooks live, so I made Obsidian work like the rest of my toolbox. They work well together, and all but the newest, ecu-ai, are already in the Obsidian community directory.

| Plugin | What it does | Get it |
| --- | --- | --- |
| **[ecu-terminal](https://github.com/erencanucarr/ecu-terminal)** | A real terminal inside Obsidian: split panes, notifications when long commands finish, and command output straight into your notes. macOS, Windows and Linux. | [Install](https://community.obsidian.md/plugins/ecu-terminal) |
| **[ecu-codekit](https://github.com/erencanucarr/ecu-codekit)** | Paste code and it lands in the right code block. Run commands from a note in the terminal, edit code files with highlighting and preview HTML side by side. | [Install](https://community.obsidian.md/plugins/ecu-codekit) |
| **[ecu-kube](https://github.com/erencanucarr/ecu-kube)** | Checks the YAML and Kubernetes manifests in your notes as you write them, and fixes typos, wrong types and removed APIs in one click. | [Install](https://community.obsidian.md/plugins/ecu-kube) |
| **[ecu-newtab](https://github.com/erencanucarr/ecu-newtab)** | A new tab that is actually useful: search, recently edited notes, bookmarks and your recent terminal commands. | [Install](https://community.obsidian.md/plugins/ecu-newtab) |
| **[ecu-ai](https://github.com/erencanucarr/ecu-ai)** | Claude Code, Codex, Gemini CLI and other AI agents in a sidebar terminal: several tabs, right-click a folder to open an agent there, send notes or selections to it. Or chat with Claude using an API key. | [Release](https://github.com/erencanucarr/ecu-ai/releases/latest) |

## ❄️ NixOS

My desktop runs NixOS, so anything I fix for it ends up as a flake others can import.

| Project | What it does |
| --- | --- |
| **[flea.nix](https://github.com/erencanucarr/flea.nix)** | [Flea](https://github.com/thisisgm/flea), the fast graphical file manager from Omarchy, on NixOS: package, NixOS and Home Manager modules, default file manager and file picker, and an optional graphite look. |
| **[arctis-chatmix.nix](https://github.com/erencanucarr/arctis-chatmix.nix)** | Makes the ChatMix wheel of the SteelSeries Arctis 7+ work on Linux with PipeWire game/chat outputs, plus battery level. [Write-up](https://erencan.me/thoughts/arctis-7-plus-chatmix-on-linux). |
| **[nixos](https://github.com/erencanucarr/nixos)** | My flake-based NixOS + Home Manager configuration: Hyprland, Quickshell, one colour palette for everything, encrypted DNS and Tailscale. |

## ✍️ Latest writing

- **[Making the Arctis 7+ ChatMix Wheel Work on Linux](https://erencan.me/thoughts/arctis-7-plus-chatmix-on-linux)**: reading the battery, finding the wheel's reports and turning it into a working game/chat mixer. *(nov 2026)*
- **[Tailscale as a Convenience Layer](https://erencan.me/thoughts/tailscale-as-a-convenience-layer)**: what it makes easier, and why it still isn't the only way in. *(nov 2026)*
- **[On Over-Engineering](https://erencan.me/thoughts/on-over-engineering)**: why the simplest thing that works is usually the right thing. *(oct 2026)*
- **[Why I Built PMGSuite for Proxmox Mail Gateway](https://erencan.me/thoughts/why-i-built-pmgsuite-for-proxmox-mail-gateway)**: turning repeated mail gateway chores into one toolkit. *(aug 2026)*

→ more at [erencan.me/thoughts](https://erencan.me/thoughts)

## 🧰 Daily toolbox

**Systems & infra**
![Linux](https://img.shields.io/badge/Linux-1a1b26?style=flat-square&logo=linux&logoColor=FCC624)
![NixOS](https://img.shields.io/badge/NixOS-1a1b26?style=flat-square&logo=nixos&logoColor=7EBAE4)
![Proxmox](https://img.shields.io/badge/Proxmox-1a1b26?style=flat-square&logo=proxmox&logoColor=E57000)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1a1b26?style=flat-square&logo=kubernetes&logoColor=326CE5)
![RKE](https://img.shields.io/badge/RKE-1a1b26?style=flat-square&logo=rancher&logoColor=0075A8)
![Zabbix](https://img.shields.io/badge/Zabbix-1a1b26?style=flat-square&logo=zabbix&logoColor=CC2936)
![Plesk](https://img.shields.io/badge/Plesk-1a1b26?style=flat-square&logo=plesk&logoColor=52BBE6)
![Cloudflare](https://img.shields.io/badge/Cloudflare-1a1b26?style=flat-square&logo=cloudflare&logoColor=F38020)
![Tailscale](https://img.shields.io/badge/Tailscale-1a1b26?style=flat-square&logo=tailscale&logoColor=white)

**Languages**
![Bash](https://img.shields.io/badge/Bash-1a1b26?style=flat-square&logo=gnubash&logoColor=4EAA25)
![Nix](https://img.shields.io/badge/Nix-1a1b26?style=flat-square&logo=nixos&logoColor=7EBAE4)
![Go](https://img.shields.io/badge/Go-1a1b26?style=flat-square&logo=go&logoColor=00ADD8)
![PHP](https://img.shields.io/badge/PHP-1a1b26?style=flat-square&logo=php&logoColor=777BB4)
![JavaScript](https://img.shields.io/badge/JavaScript-1a1b26?style=flat-square&logo=javascript&logoColor=F7DF1E)
![C](https://img.shields.io/badge/C-1a1b26?style=flat-square&logo=c&logoColor=A8B9CC)
![MariaDB](https://img.shields.io/badge/MariaDB-1a1b26?style=flat-square&logo=mariadb&logoColor=white)

## 📫 Say hello

I'm always happy to talk about **privacy, open source and distributed systems**, or just to say hi.
Drop a line at **[hi@erencan.me](mailto:hi@erencan.me)** or find me on **[LinkedIn](https://linkedin.com/in/erencanucar)**.

<div align="center">
<sub>think simple and do it.</sub>
</div>
