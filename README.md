<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Eren Can, system & platform engineer. Think simple and do it." width="100%">
</picture>

<div align="center">

[![Website](https://img.shields.io/badge/erencan.dev-000000?style=flat-square&logo=googlechrome&logoColor=white)](https://erencan.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-000000?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/erencanucar)
[![Email](https://img.shields.io/badge/hi@erencan.dev-000000?style=flat-square&logo=maildotru&logoColor=white)](mailto:hi@erencan.dev)
[![RSS](https://img.shields.io/badge/RSS-000000?style=flat-square&logo=rss&logoColor=white)](https://erencan.dev/index.xml)

</div>


I keep servers, mail gateways and networks running, and when I catch myself doing the same task twice, I turn it into a tool. Most of those tools end up here as open source on GitHub. I write about the problems behind them at **[erencan.dev](https://erencan.dev)**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/built-dark.svg">
  <img src="assets/built-light.svg" alt="Things I've built" width="100%">
</picture>

| Project | What it does | Stack |
| --- | --- | --- |
| **[Prune](https://github.com/erencanucarr/prune)** | Strips tracking parameters from links before they leave your browser. A Manifest V3 successor to ClearURLs, with [self-hosted rules](https://github.com/erencanucarr/prune-rules). | JS · Python |
| **[WHOIZ](https://whoiz.tr)** | A WHOIS system. Query everything. | Web |
| **[Mimir](https://github.com/erencanucarr/mimir)** | Self-hosted bookmark, history and tab sync for the Helium browser: a dashboard, bookmark versions and a guard against mass deletes. | Go · JS |
| **[Ramnesia](https://github.com/erencanucarr/ramnesia)** | Chrome extension that puts idle tabs to sleep on your rules (per-site timers, locks, RAM-pressure mode) and shows how much memory you got back. | JS |
| **[DNSRator](https://github.com/erencanucarr/dnsrator)** | DNS lookup extension for Chrome ([Firefox build](https://github.com/erencanucarr/dnsrator-firefox)). | JS |
| **[Server IP](https://github.com/erencanucarr/serverip)** | Chrome extension that shows the server IP (or your alias for it) of the site you are on. | JS |
| **[converter](https://github.com/erencanucarr/converter)** | CSV ⇄ JSON ⇄ XML conversion in Go, standard library only. | Go |
| **[goQR](https://github.com/erencanucarr/goQR)** | QR code generator written in Go. | Go |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/obsidian-dark.svg">
  <img src="assets/obsidian-light.svg" alt="Obsidian" width="100%">
</picture>

My notes are where my runbooks live, so I made Obsidian work like the rest of my toolbox. They work well together; most are in the Obsidian community directory, and the newest are on their GitHub releases until they get there.

| Plugin | What it does | Get it |
| --- | --- | --- |
| **[ecu-terminal](https://github.com/erencanucarr/ecu-terminal)** | A real terminal inside Obsidian: split panes, notifications when long commands finish, and command output straight into your notes. macOS, Windows and Linux. | [Install](https://community.obsidian.md/plugins/ecu-terminal) |
| **[ecu-codekit](https://github.com/erencanucarr/ecu-codekit)** | Paste code and it lands in the right code block. Run commands from a note in the terminal, edit code files with highlighting and preview HTML side by side. | [Install](https://community.obsidian.md/plugins/ecu-codekit) |
| **[ecu-kube](https://github.com/erencanucarr/ecu-kube)** | Checks the YAML and Kubernetes manifests in your notes as you write them, and fixes typos, wrong types and removed APIs in one click. | [Install](https://community.obsidian.md/plugins/ecu-kube) |
| **[ecu-newtab](https://github.com/erencanucarr/ecu-newtab)** | A new tab that is actually useful: search, recently edited notes, bookmarks and your recent terminal commands. | [Install](https://community.obsidian.md/plugins/ecu-newtab) |
| **[ecu-gitgraph](https://github.com/erencanucarr/ecu-gitgraph)** | A Git graph like the one in VS Code: branches, merges, tags and the commits you haven't pushed yet, with diffs, for the vault and any repository on your computer. | [Install](https://community.obsidian.md/plugins/ecu-gitgraph) |
| **[ecu-ai](https://github.com/erencanucarr/ecu-ai)** | Claude Code, Codex, Gemini CLI and other AI agents in a sidebar terminal: several tabs, right-click a folder to open an agent there, send notes or selections to it. Or chat with Claude using an API key. | [Release](https://github.com/erencanucarr/ecu-ai/releases/latest) |
| **[ecu-highlight](https://github.com/erencanucarr/ecu-highlight)** | Highlights in colours that mean something (important, question, idea, source…), a colour menu on selection, and a panel that lists them for a note or the whole vault. Reads Highlightr's markup too. | [Release](https://github.com/erencanucarr/ecu-highlight/releases/latest) |
| **[ecu-tables](https://github.com/erencanucarr/ecu-tables)** | Paste from Excel, Google Sheets or a web page and get a clean Markdown table. Plus formatting, transpose, a size picker and CSV in and out. | [Release](https://github.com/erencanucarr/ecu-tables/releases/latest) |

And two themes to go with them:

| Theme | Look |
| --- | --- |
| **[Ecu Slate](https://github.com/erencanucarr/ecu-slate)** | Cool blue-grey with a light twin: the editor sits as an inset panel with hairline edges, and callouts are drawn in detail. |
| **[Ecu Dot](https://github.com/erencanucarr/ecu-dot)** | Monochrome, dot-matrix headings and one red accent. |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/nixos-dark.svg">
  <img src="assets/nixos-light.svg" alt="NixOS" width="100%">
</picture>

My desktop runs NixOS, so anything I fix for it ends up as a flake others can import.

| Project | What it does |
| --- | --- |
| **[flea.nix](https://github.com/erencanucarr/flea.nix)** | [Flea](https://github.com/thisisgm/flea), the fast graphical file manager from Omarchy, on NixOS: package, NixOS and Home Manager modules, default file manager and file picker, and an optional graphite look. |
| **[arctis-chatmix.nix](https://github.com/erencanucarr/arctis-chatmix.nix)** | Makes the ChatMix wheel of the SteelSeries Arctis 7+ work on Linux with PipeWire game/chat outputs, plus battery level. [Write-up](https://erencan.dev/thoughts/arctis-7-plus-chatmix-on-linux). |
| **[nixos](https://github.com/erencanucarr/nixos)** | My flake-based NixOS + Home Manager configuration: Hyprland, Quickshell, one colour palette for everything, encrypted DNS and Tailscale. |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/writing-dark.svg">
  <img src="assets/writing-light.svg" alt="Latest writing" width="100%">
</picture>

- **[Making the Arctis 7+ ChatMix Wheel Work on Linux](https://erencan.dev/thoughts/arctis-7-plus-chatmix-on-linux)**: reading the battery, finding the wheel's reports and turning it into a working game/chat mixer. *(nov 2026)*
- **[Tailscale as a Convenience Layer](https://erencan.dev/thoughts/tailscale-as-a-convenience-layer)**: what it makes easier, and why it still isn't the only way in. *(nov 2026)*
- **[On Over-Engineering](https://erencan.dev/thoughts/on-over-engineering)**: why the simplest thing that works is usually the right thing. *(oct 2026)*
- **[Why I Built PMGSuite for Proxmox Mail Gateway](https://erencan.dev/thoughts/why-i-built-pmgsuite-for-proxmox-mail-gateway)**: turning repeated mail gateway chores into one toolkit. *(aug 2026)*

→ more at [erencan.dev/thoughts](https://erencan.dev/thoughts)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/toolbox-dark.svg">
  <img src="assets/toolbox-light.svg" alt="Daily toolbox" width="100%">
</picture>

`SYSTEMS & INFRA`
![Linux](https://img.shields.io/badge/Linux-1a1b26?style=flat-square&logo=linux&logoColor=FCC624)
![NixOS](https://img.shields.io/badge/NixOS-1a1b26?style=flat-square&logo=nixos&logoColor=7EBAE4)
![Proxmox](https://img.shields.io/badge/Proxmox-1a1b26?style=flat-square&logo=proxmox&logoColor=E57000)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1a1b26?style=flat-square&logo=kubernetes&logoColor=326CE5)
![RKE](https://img.shields.io/badge/RKE-1a1b26?style=flat-square&logo=rancher&logoColor=0075A8)
![Zabbix](https://img.shields.io/badge/Zabbix-1a1b26?style=flat-square&logo=zabbix&logoColor=CC2936)
![Plesk](https://img.shields.io/badge/Plesk-1a1b26?style=flat-square&logo=plesk&logoColor=52BBE6)
![Cloudflare](https://img.shields.io/badge/Cloudflare-1a1b26?style=flat-square&logo=cloudflare&logoColor=F38020)
![Tailscale](https://img.shields.io/badge/Tailscale-1a1b26?style=flat-square&logo=tailscale&logoColor=white)

`LANGUAGES`
![Bash](https://img.shields.io/badge/Bash-1a1b26?style=flat-square&logo=gnubash&logoColor=4EAA25)
![Nix](https://img.shields.io/badge/Nix-1a1b26?style=flat-square&logo=nixos&logoColor=7EBAE4)
![Go](https://img.shields.io/badge/Go-1a1b26?style=flat-square&logo=go&logoColor=00ADD8)
![PHP](https://img.shields.io/badge/PHP-1a1b26?style=flat-square&logo=php&logoColor=777BB4)
![JavaScript](https://img.shields.io/badge/JavaScript-1a1b26?style=flat-square&logo=javascript&logoColor=F7DF1E)
![C](https://img.shields.io/badge/C-1a1b26?style=flat-square&logo=c&logoColor=A8B9CC)
![MariaDB](https://img.shields.io/badge/MariaDB-1a1b26?style=flat-square&logo=mariadb&logoColor=white)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hello-dark.svg">
  <img src="assets/hello-light.svg" alt="Say hello" width="100%">
</picture>

I'm always happy to talk about **privacy, open source and distributed systems**, or just to say hi.
Drop a line at **[hi@erencan.dev](mailto:hi@erencan.dev)** or find me on **[LinkedIn](https://linkedin.com/in/erencanucar)**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <img src="assets/footer-light.svg" alt="think simple and do it." width="100%">
</picture>
