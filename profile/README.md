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
| Synapse | [mx.petalcat.dev](https://mx.petalcat.dev) | Matrix homeserver |
| Nextcloud | [cloud.petalcat.dev](https://cloud.petalcat.dev) | File sync + calendar |
| Jellyfin | [jellyfin.petalcat.dev](https://jellyfin.petalcat.dev) | Media server |
| Authentik | [auth.petalcat.dev](https://auth.petalcat.dev) | SSO / OIDC provider |
| Uptime Kuma | [kuma.petalcat.dev](https://kuma.petalcat.dev) | Uptime monitoring |
| tranquil-pds | [pds.petalcat.dev](https://pds.petalcat.dev) | AT Protocol personal data server |
| CollegeMap | [college.petalcat.dev](https://college.petalcat.dev) | Map of where friends are at school, with a break calendar that shows when everyone is free. |
| OpenWebUI | [webui.petalcat.dev](https://webui.petalcat.dev) | Local LLM inference |

Most projects live in [the monorepo](https://github.com/PetalNet/monorepo), the public PetalNet.

## Apps

| App | What it is |
|---|---|
| [Point](https://github.com/PetalNet/monorepo/tree/main/apps/point) | Matrix for location: self-hostable, end-to-end-encrypted, federatable location sharing |
| [courier](https://github.com/PetalNet/monorepo/tree/main/apps/courier) | Reliability-first Matrix relay bot, a drop-in successor to matrix-bot |
| [PetalBoard](https://github.com/PetalNet/monorepo/tree/main/apps/petalboard) | Mobile-friendly event coordination: create an event, share a link, manage signups without guest accounts |
| [Slide](https://github.com/PetalNet/monorepo/tree/main/apps/slide) | Real-time presentation and audience voting platform |
| [CollegeMap](https://github.com/PetalNet/monorepo/tree/main/apps/collegemap) | Map of where friends are at school, with a break calendar that shows when everyone is free. |
| [Clarity](https://github.com/PetalNet/monorepo/tree/main/apps/clarity) | SearXNG search frontend with grounded, source-checked AI answers ([clarity.petalcat.dev](https://clarity.petalcat.dev)) |
| [Relics](https://github.com/PetalNet/monorepo/tree/main/apps/relics) | Collections for physical NFC and QR collectibles, claimed without an account |
| [Nexus](https://github.com/PetalNet/Nexus) | Unified self-hosted media platform: one interface for Jellyfin, Calibre-Web, RomM, Invidious, and more |
| [spectral](https://github.com/PetalNet/spectral) | A planetarium for the stellar classification sequence ([spectral.petalcat.dev](https://spectral.petalcat.dev)) |
| [GitHub PlantUML](https://github.com/PetalNet/monorepo/tree/main/apps/github-plantuml) | Browser extension that renders PlantUML files and rich diffs on GitHub |
| [gh-matrix-notify](https://github.com/PetalNet/monorepo/tree/main/apps/gh-matrix-notify) | Posts sanitized summaries of GitHub notifications into Matrix rooms |
| [chatterbox-wyoming](https://github.com/PetalNet/monorepo/tree/main/apps/chatterbox-wyoming) | Wyoming text-to-speech server for Chatterbox Turbo |

## Packages

| Package | What it is |
|---|---|
| [effect-api](https://github.com/PetalNet/monorepo/tree/main/packages/effect-api) | Effect Schema operations exposed consistently as REST, OpenAPI, and MCP |
| [effect-sveltekit](https://github.com/PetalNet/monorepo/tree/main/packages/effect-sveltekit) | A managed Effect runtime boundary for SvelteKit requests |
| [vault-engine](https://github.com/PetalNet/monorepo/tree/main/packages/vault-engine) | Knowledge store for agents: Loro CRDT documents, a generated Obsidian projection, and a claim index |
| [vault-cite](https://github.com/PetalNet/monorepo/tree/main/packages/vault-cite) | Evidence layer for vault-engine: saved sources with SHA-256 identity, extracted text, and full-text search |
| [clarity-mcp](https://github.com/PetalNet/monorepo/tree/main/apps/clarity-mcp) | MCP server that exposes Clarity as a web search engine for Claude Code or any MCP client |
| [envgen](https://github.com/PetalNet/monorepo/tree/main/apps/envgen) | Builds a game-ready Unreal environment from public elevation and imagery for a site boundary |
| [umldoclet](https://github.com/PetalNet/umldoclet) | Fork of UMLDoclet, which generates PlantUML diagrams in Javadoc, that also draws `Map` associations and opt-in method dependencies |
| [umldoclet-intellij](https://github.com/PetalNet/umldoclet-intellij) | Generate PlantUML class diagrams via UMLDoclet in IntelliJ |

## Naming

Services and tooling follow The Good Place theme.
