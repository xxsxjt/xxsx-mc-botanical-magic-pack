[English](README.md) | [简体中文](README.zh-CN.md)

# Botanical Magic Modpack (`xxsx-mc-botanical-magic-pack`)

Version-controlled configuration, KubeJS scripts, FTB Quests, and menu/resource overrides for the **Minecraft 1.20.1 / Forge 47.4.20** *Botanical Magic* modpack instance.

## Tracked Directories

| Directory | Contents |
| --- | --- |
| `kubejs/` | `server_scripts`, `startup_scripts`, `client_scripts`, custom item assets & datapacks |
| `config/ftbquests/` | Quest book chapters (`quests/chapters/*.snbt`) |
| `config/` | Mod configurations (excluding per-world folders and large caches) |
| `defaultconfigs/` | FTB default configs |
| `packmenu/` & `resourcepacks/` | Main menu layout and localization resource packs |

## Deployment & Exclusions

- Mirror the repository root into your Minecraft instance directory (`scripts/deploy.ps1`).
- Large binaries and runtime files (`mods/`, saves, logs, `kubejs/probe`, `options.txt`, YSM caches) are intentionally excluded; see `docs/MODLIST.md`, `docs/CHANGELOG.md`, and `docs/TETRA.md`.
- Original scripts and configurations are licensed under GNU AGPLv3; third-party mods, resource packs, and translations remain under their respective authors' licenses.

## Governance & Compliance

- [NOTICE.md](./NOTICE.md) — Original authorship, public references & non-affiliation notice
- [CONTRIBUTING.md](./CONTRIBUTING.md) — Contribution & bilingual documentation guidelines
- [SECURITY.md](./SECURITY.md) — Security policy & issue reporting
- [CHANGELOG.md](./CHANGELOG.md) — Version history
- [LICENSE](./LICENSE) — GNU AGPLv3
