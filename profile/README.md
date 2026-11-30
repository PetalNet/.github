# PetalNet

Personal homelab and self-hosted software ecosystem.

## Infrastructure

| Layer | What |
|---|---|
| Hypervisor | Proxmox VE |
| Docker host | Debian VM, Docker + containerd |
| Networking | UniFi |
| DNS / proxy | Cloudflare + Traefik (`*.petalcat.dev` wildcard) |

## Services

| Service | URL | Purpose |
|---|---|---|
| Synapse | `mx.petalcat.dev` | Matrix homeserver |
| Nextcloud | `cloud.petalcat.dev` | File sync + calendar |
| Jellyfin | `jellyfin.petalcat.dev` | Media server |
| Authentik | `auth.petalcat.dev` | SSO / OIDC provider |
| Uptime Kuma | `kuma.petalcat.dev` | Uptime monitoring |
| tranquil-pds | `pds.petalcat.dev` | AT Protocol personal data server |
| CollegeMap | `college.petalcat.dev` | Campus map app |
| OpenWebUI | `webui.petalcat.dev` | Local LLM inference |

## Repos

| Repo | Purpose |
|---|---|
| [monorepo](https://github.com/PetalNet/monorepo) | The public PetalNet: apps and shared libraries (TypeScript, Rust, Python) |
| [Nexus](https://github.com/PetalNet/Nexus) | Unified self-hosted media platform: one interface for Jellyfin, Calibre-Web, RomM, Invidious, and more |
| [spectral](https://github.com/PetalNet/spectral) | A planetarium for the stellar classification sequence ([spectral.petalcat.dev](https://spectral.petalcat.dev)) |
| [umldoclet-intellij](https://github.com/PetalNet/umldoclet-intellij) | Generate PlantUML class diagrams, with field associations, via UMLDoclet in IntelliJ |
| [umldoclet](https://github.com/PetalNet/umldoclet) | Fork of UMLDoclet that also draws `Map` associations and opt-in method dependencies |

## In the monorepo

| Project | Purpose |
|---|---|
| [Point](https://github.com/PetalNet/monorepo/tree/main/apps/point) | Matrix for location: self-hostable, end-to-end-encrypted, federatable location sharing |
| [courier](https://github.com/PetalNet/monorepo/tree/main/apps/courier) | Reliability-first Matrix relay bot (Rust), successor to matrix-bot |
| [PetalBoard](https://github.com/PetalNet/monorepo/tree/main/apps/petalboard) | Mobile-friendly event coordination and signups, no guest accounts |
| [Slide](https://github.com/PetalNet/monorepo/tree/main/apps/slide) | Real-time presentation and audience voting platform |
| [CollegeMap](https://github.com/PetalNet/monorepo/tree/main/apps/collegemap) | Campus map app |
| [Clarity](https://github.com/PetalNet/monorepo/tree/main/apps/clarity) | Custom SearXNG frontend, plus [clarity-mcp](https://github.com/PetalNet/monorepo/tree/main/apps/clarity-mcp) to use it as an MCP web search |
| [Numbat sheet](https://github.com/PetalNet/monorepo/tree/main/apps/numbat-sheet) | Browser spreadsheet whose cells are Numbat expressions, compiled to WebAssembly |
| [Relics](https://github.com/PetalNet/monorepo/tree/main/apps/relics) | Collections for physical NFC and QR collectibles, claimed without an account |
| [GitHub PlantUML](https://github.com/PetalNet/monorepo/tree/main/apps/github-plantuml) | Browser extension that renders PlantUML files and diffs on GitHub |
| [gh-matrix-notify](https://github.com/PetalNet/monorepo/tree/main/apps/gh-matrix-notify) | Posts GitHub notification summaries into a Matrix room |
| [chatterbox-wyoming](https://github.com/PetalNet/monorepo/tree/main/apps/chatterbox-wyoming) | Wyoming text-to-speech server for Chatterbox Turbo |
| [effect-api](https://github.com/PetalNet/monorepo/tree/main/packages/effect-api) | Effect Schema operations exposed as REST, OpenAPI, and MCP |
| [effect-sveltekit](https://github.com/PetalNet/monorepo/tree/main/packages/effect-sveltekit) | Managed Effect runtime boundary for SvelteKit requests |
| [vault-engine](https://github.com/PetalNet/monorepo/tree/main/packages/vault-engine) | Knowledge store for agents: Loro CRDT claims, Obsidian projection, recall |

## Naming

Services and tooling follow The Good Place theme.
