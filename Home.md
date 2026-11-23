Welcome to the **SEPARE-WORLD-ITEMS** wiki!

## Language Translated:

Translated plugin here: https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/tree/master/langs

---

## Download

**Latest (BETA / pre-release):** [Download 3.0.0-beta-1 (Plugin + Fabric / NeoForge / Forge mods) / Minecraft Version Support 1.8.8 - 26.3 ](https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/releases/tag/3.0.0-beta-1)

> What's new in 3.0.0-beta-1: multi-platform rewrite. Plugin jars for Java 8 / 17 / 21 (WorldGuard 6 + 7), new **Fabric / NeoForge / Forge** server-side mods with Curios, Trinkets, Accessories, YAWP, Flan and Open Parties and Claims support, and a new developer API. See [Version 3 (BETA)](#version-3-beta--plugin--mods) and [Change Logs](Change-Logs).
>
> 3.0.0-beta-1 is a **pre-release**: make a **backup** of `plugins/SepareWorldItems/` before updating from 2.x. **2.0.1 remains the stable version.**

**Stable:** [Download 2.0.1 (Folia Support - WorldGuard Support BETA! - Storage Options - And More!) / Minecraft Version Support 1.8.8 - 26.1.2 ](https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/releases/)

[Download 2.0.0-DEV-104 (Folia Support) / Minecraft Version Support 1.8.8 - 1.21.10 ](https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/releases/tag/2.0.0-DEV-104)

[Download 1.2.26 (Legacy plugin version no maintenance) / Minecraft Version Support 1.8.8 - 1.21.4 ](https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/releases/tag/1.2.26)

[Languages Legacy](https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/tree/master/Legacy/)


---

## Documentation (2.0.0+)

- [Installation](Installation)
- [Config](Config)
- [Commands](Commands)
- [Permissions](Permissions)
- [Storage Backends](Storage-Backends)
- [WorldGuard Regions](WorldGuard-Regions)
- [Change Logs & Retention](Change-Logs)
- [Migrations & Backups](Migrations-and-Backups)
- [API (BETA)](API)
- [Troubleshooting](Troubleshooting)
- [Mods (Fabric / NeoForge / Forge) — 3.0.0 BETA](Mods)

## Quick Start (2.0.0+)

1. Install the plugin and start the server once.
2. Open `plugins/SepareWorldItems/config.yml`.
3. Configure `groups:` and `worlds:` to separate worlds.
4. Choose a storage backend in `storage.type` (YAML recommended first).
5. Restart the server.

## Important notes

- YAML and SQLite are the most stable.
- MySQL/MariaDB/MongoDB/Redis are **BETA** in 2.0.0.
- WorldGuard region switching is **BETA**. Test before production and keep backups.
- 3.0.0-beta-1 is a **pre-release** (plugin + mods). The plugin upgrades a 2.0.0 `config.yml` automatically, but back up `plugins/SepareWorldItems/` first.

## Support / Bug reports

- GitHub Issues: https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/issues
- Before reporting: include server type (Paper/Folia/etc), Minecraft version, plugin version, storage type, and full console logs.

## Dev Versions, BETA, ALPHA.

[Download / Dev-Version (2.0.0-DEV-104) | RECODE AND NEW Versions](https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/releases)


---

## Dependencies (Optional)

- (RECOMENDATED!) MultiverseCore: [https://dev.bukkit.org/projects/multiverse-core](https://dev.bukkit.org/projects/multiverse-core)
- [MyWorlds](https://www.spigotmc.org/resources/myworlds.39594/)

---

## Version 3 (BETA) — plugin + mods

> 3.0.0-beta-1 is a **pre-release**. Test it before production and keep backups. The tables below are for v3 only; the v2 tables are under [Version Support](#version-support).

SepareWorldItems v3 runs on Bukkit-based servers **and** as a server-side mod (also singleplayer/LAN), with one shared core, one config format and one developer API.

### Plugin (Spigot, Paper, Purpur, Folia)

| Jar | Minecraft | Server Java |
| --- | --------- | ----------- |
| `SepareWorldItems-bukkit-3.0.0-beta-1-java8.jar` | 1.8.8 – 1.16.5 | 8+ |
| `SepareWorldItems-bukkit-3.0.0-beta-1-java17.jar` | 1.17 – 1.20.4 | 17+ |
| `SepareWorldItems-bukkit-3.0.0-beta-1-java21.jar` | 1.20.5 – 26.x | 21+ |

WorldGuard regions work with **WorldGuard 6** (1.8.8 – 1.12.2) and **WorldGuard 7** (1.13 – 26.x).

### Mods (Fabric, NeoForge, Forge)

| Minecraft Version | Fabric | NeoForge | Forge |
| ----------------- | ------ | -------- | ----- |
| 26.3, 26.2, 26.1.2 | ✅ (Java 25) | ✅ | ✅ |
| 1.21.11 | ✅ | ✅ | ✅ |
| 1.21.1 | ✅ | ✅ | ✅ |
| 1.20.6, 1.19.4, 1.18.2 | ✅ | :x: | :x: |
| 1.16.5 | ✅ (Java 8) | :x: | :x: |
| 1.12.2 | ✅ Legacy Fabric | :x: | :x: |

Mod jars: `SepareWorldItems-<fabric|neoforge|forge>-<minecraft>-3.0.0-beta-1.jar`. All versions above passed the in-game self test. See [Mods](Mods) for config, integrations and commands.

---

## Version Support

> Plugin support. For the 3.0.0-beta-1 jars and the mods see [Version 3 (BETA)](#version-3-beta--plugin--mods).

> Lasted Update (3.0.0-beta-1):
- Currently Bukkit base is not used, Spigot or other versions are used.

| Minecraft Version | Spigot | Paper | Purpur | Folia | Mods + Plugins Servers |
| -------------- | ------ | ----- | ------ | ------ | ------ |
| 26.3 | ✅ | ✅ | ✅ | ✅ | ❔ Not Full Testing |
| 26.2 | ✅ | ✅ | ✅ | ✅ | ❔ Not Full Testing |
| 26.1.2 | ✅ | ✅ | ✅ | ✅ | ❔ Not Full Testing | |
| 1.21.11 | ✅ | ✅ | ✅ | ✅ | ❔ Not Full Testing | |
| 1.21.10 | ✅ | ✅ | ✅ | ✅ | ❔ Not Full Testing | |
| 1.21 > 1.21.9 | ✅ | ✅ | ✅ | ✅ | ❔ Not Full Testing |


> Lasted Update (2.0.1 / 3.0.0-beta-1):
- Currently Bukkit base is not used, Spigot or other versions are used.

| Minecraft Version | Spigot | Paper | Purpur | Folia | CatServer (❔ No Testing) | MoHist (❔ No Testing) |
| -------------- | ------ | ----- | ------ | ------- | ---- | ---- |
| 26.3 | ✅ | ✅ | ✅ | ❔ No Testing |
| 26.2 | ✅ | ✅ | ✅ | ❔ No Testing |
| 26.1.2 | ✅ | ✅ | ✅ | ❔ No Testing |
| 1.21.11 | ✅ | ✅ | ✅ | ❔ No Testing |
| 1.21.10 | ✅ | ✅ | ✅ | ❔ No Testing |
| 1.21 > 1.21.9 | ✅ | ✅ | ✅ | ❔ No Testing |
| 1.20 > 1.20.6| ✅ | ✅ | ✅ | ❔ No Testing |
| 1.19 > 1.19.4 | ✅ | ✅ | ✅ | ❔ No Testing |
| 1.18 > 1.18.2 | ✅ | ✅ | ✅ | :x: |
| 1.17 > 1.17.1 | ✅ | ✅ | ✅ | :x: |
| 1.16 > 1.16.5 | ✅ | ✅ | ✅ | :x: |
| 1.15 > 1.15.2 | ✅ | ❔ No Testing | ❔ No Testing | :x: |
| 1.14 > 1.14.4 | ✅ | ❔ No Testing | ❔ No Testing | :x: |
| 1.13 > 1.13.2 | ✅ | ❔ No Testing | ❔ No Testing | :x: |
| 1.12.2 | ✅ | ❔ No Testing | :x: | :x: |
| 1.12 > 1.12.1 | ✅ | ❔ No Testing | :x: | :x: |
| 1.11 > 1.11.2 | ✅ | ❔ No Testing | :x: | :x: |
| 1.10 > 1.10.2 | ✅ | ❔ No Testing | :x: | :x: |
| 1.9 > 1.9.4 | ✅ | ❔ No Testing | :x: | :x: |
| 1.8.8 > 1.8.9 | ✅ | ❔ No Testing | :x: | :x: |
| 1.8 > 1.8.7 | :x: | :x: | :x: | :x: |
| 1.7 > 1.7.10 | :x: | :x: | :x: | :x: |
| < 1.7 < | :x: | :x: | :x: | :x: |

---

## Download Legacy

[Download 1.2.x / LASTED Legacy Versiion](https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/tree/master/Legacy/)

[Download / 1.17-1.19 Version Java 17 (SepareWorldItems-1.2.18.jar) ](https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/blob/master/SepareWorldItems-Downloads/Updates/SepareWorldItems-1.2.18.jar)

[Dowlnoad / 1.8-1.16 Version java 11 (SepareWorldItems-1.2.18-Legacy.jar) ](https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/blob/master/SepareWorldItems-Downloads/Updates/SepareWorldItems-1.2.18-Legacy.jar)

[Download / FINAL ALPHA Bypass Option (V10) (1.2.19-DEV-117)](https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/tree/master/SepareWorldItems-Downloads/Dev-Version/Version%201.2.19-DEVS/SepareWorldItems-1.2.19-DEV-117.jar)
