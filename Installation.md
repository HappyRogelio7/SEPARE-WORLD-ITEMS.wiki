# Installation

## Requirements

- Spigot / Paper / Purpur / Folia
- Java version required by your server (the project is built with Java 21)

## Install

1. Download a release from GitHub Releases.
2. Put the JAR into `plugins/`.
3. Start the server once.
4. Configure `plugins/SepareWorldItems/config.yml`.
5. Restart the server.

## Optional dependencies

- WorldGuard (region groups, BETA)
- EssentialsX (integration)
- AuraSkills (integration)
- PlaceholderAPI (placeholders)
- ViaVersion (optional)

---

## Version 3 (3.0.0-beta-1, BETA)

Download: https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/releases/tag/3.0.0-beta-1

> Pre-release. Make a **backup** of `plugins/SepareWorldItems/` before updating from 2.x. A 2.0.0 `config.yml` is upgraded to 3.0.0 automatically (same keys).

### Plugin (Spigot, Paper, Purpur, Folia)

v3 ships **three plugin jars**. Pick the one that matches your Minecraft version (install only one):

| Jar | Minecraft | Server Java |
| --- | --------- | ----------- |
| `SepareWorldItems-bukkit-3.0.0-beta-1-java8.jar` | 1.8.8 – 1.16.5 | 8+ |
| `SepareWorldItems-bukkit-3.0.0-beta-1-java17.jar` | 1.17 – 1.20.4 | 17+ |
| `SepareWorldItems-bukkit-3.0.0-beta-1-java21.jar` | 1.20.5 – 26.x | 21+ |

1. Put the jar into `plugins/`.
2. Start the server once.
3. Configure `plugins/SepareWorldItems/config.yml`.
4. Restart the server.

WorldGuard regions work with **WorldGuard 6** (1.8.8 – 1.12.2) and **WorldGuard 7** (1.13 – 26.x). See [WorldGuard Regions](WorldGuard-Regions).

### Mod (Fabric, NeoForge, Forge)

The mod is server-side (it also works in singleplayer/LAN).

1. Download `SepareWorldItems-<fabric|neoforge|forge>-<minecraft>-3.0.0-beta-1.jar` for your loader and Minecraft version.
2. Put it into `mods/`.
3. Fabric also needs **Fabric API**; Minecraft 1.12.2 needs **Legacy Fabric API**.
4. Start once and configure `config/separeworlditems/config.yml`.

Supported versions, data paths and integrations: see [Mods](Mods).

Do not install the `separeworlditems-api` jar on a server: it is only for developers to compile against. See [API](API).
