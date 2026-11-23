# Mods (Fabric / NeoForge / Forge) — 3.0.0 BETA

Since **3.0.0-beta-1** SepareWorldItems is also available as a server-side mod (also works in singleplayer/LAN). It uses the same core, the same config keys and the same developer API as the plugin.

Status: **BETA** (pre-release). Test before production and keep backups.

Download: https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/releases/tag/3.0.0-beta-1

## Supported loaders and versions

| Minecraft Version | Fabric | NeoForge | Forge |
| ----------------- | ------ | -------- | ----- |
| 26.3, 26.2, 26.1.2 | ✅ (Java 25) | ✅ | ✅ |
| 1.21.11 | ✅ | ✅ | ✅ |
| 1.21.1 | ✅ | ✅ | ✅ |
| 1.20.6, 1.19.4, 1.18.2 | ✅ | :x: | :x: |
| 1.16.5 | ✅ (Java 8) | :x: | :x: |
| 1.12.2 | ✅ Legacy Fabric | :x: | :x: |

Every version above passed the in-game self test for 3.0.0-beta-1.

## Install

1. Download `SepareWorldItems-<fabric|neoforge|forge>-<minecraft>-3.0.0-beta-1.jar`.
2. Put it into `mods/`.
3. Fabric also needs **Fabric API**; 1.12.2 needs **Legacy Fabric API**.
4. Start once, then edit the config.

## Files

| What | Where |
| ---- | ----- |
| Config | `config/separeworlditems/config.yml` |
| Languages | `config/separeworlditems/langs/<lang>.yml` |
| Player data | `<world save>/separeworlditems/` (each singleplayer world keeps its own data) |
| SQLite file | `<world save>/separeworlditems/separeworlditems.sqlite` |
| Backups | `<world save>/separeworlditems/backups/` |

## Config differences vs. the plugin

The keys are the same as the plugin (see [Config](Config)). Differences:

- `worlds:` uses **dimension ids**:

```yml
worlds:
  "minecraft:overworld": default
  "minecraft:the_nether": default
  "minecraft:the_end": default
```

- `settings.health-options.type`: `VANILLA` (default; `BUKKIT` is accepted as an alias) or `CUSTOM` (another mod manages health).
- Extra save toggles for slot mods: `settings.options.saves.curios`, `trinkets`, `accessories`.
- Region/claim groups are configured under `regions:` (instead of `worldguard-regions:`), see below.
- No `integrations:`, `change-logs`, `migration` or `essentialsx`/`auraskills` sections. Changing `storage.type` requires a restart and data is **not** migrated automatically between types.
- `settings.auto-configure-worlds: true` adds unlisted dimensions to the default group on server start (this rewrites the file and removes its comments).

## Storage

`YAML`, `SQLITE`, `MYSQL`, `MARIADB`, `MONGODB`, `REDIS` — drivers are bundled in the jar. Same keys as the plugin, see [Storage Backends](Storage-Backends).

> **Warning: do not share a database between a mod server and a plugin server.**
> Mods store items as SNBT; the plugin stores them in Bukkit format. The mod refuses to load plugin records (instead of losing items).

## Backups

Zip of the data folder + config in `<world save>/separeworlditems/backups/`. Configured in `settings.backups` (same keys as the plugin). Manual backup: `/swi backup`.

## Languages

The mod uses the same `langs/<lang>.yml` files as the plugin (`settings.langs.lang`), downloaded to `config/separeworlditems/langs/`. Mod messages are under the `mod:` key of the language file. Missing keys fall back to the bundled copy of the same language, then to `en_US`.

## Integrations

Activated automatically when the mod is installed:

| Mod | What SepareWorldItems does |
| --- | -------------------------- |
| Curios (NeoForge) | Curio slots (and cosmetic slots) are saved per group |
| Trinkets (Fabric) | Trinket slots are saved per group |
| Accessories (Fabric / NeoForge) | Accessory slots (and cosmetic slots) are saved per group; takes over when it emulates Curios/Trinkets |
| YAWP | Region name → group, like `worldguard-regions` |
| Flan | Group per claim, per owner, for admin claims or any claim |
| Open Parties and Claims | Group per party, per owner or any claimed chunk |
| Create and other content mods | Their items (with all their data) are saved and restored untouched |

Items that do not fit in the destination group (e.g. fewer accessory slots) are given back to the player, never deleted.

If an installed mod version is not compatible, only that integration is disabled (with a warning in the console).

### Slot toggles

```yml
settings:
  options:
    saves:
      curios: true          # NeoForge
      trinkets: true        # Fabric
      accessories: true     # Fabric / NeoForge
```

### Region / claim groups (YAWP, Flan, Open Parties and Claims)

While a player stands in a configured area they use that group's data; leaving it switches back to the dimension's group.

```yml
regions:
  enabled: false
  check-interval-ticks: 10   # an area must be seen on two checks in a row before switching
  groups:
    - regiongroup

  # YAWP: region name -> group, per dimension or "*" for every dimension (highest priority wins)
  yawp:
    "*":
      spawn: regiongroup

  # Flan: checked in this order, first match wins
  flan:
    claims: {}          # claim uuid or claim name -> group
    owners: {}          # owner uuid -> group
    admin-claims: ""    # group for admin claims, "" = none
    any-claim: ""       # group for any other claim, "" = none

  # Open Parties and Claims: checked in this order, first match wins
  opac:
    owners: {}          # owner uuid -> group
    parties: {}         # party uuid or party name -> group
    any-claim: ""       # group for any other claimed chunk, "" = none
```

## Commands

- `/swi` — version, loader, storage and groups
- `/swi group [player]` — show the current group of a player
- `/swi reload` — reload config + language
- `/swi backup` — create a manual backup zip

## Permissions

- `separeworlditems.admin` — admin commands.

Uses LuckPerms through **fabric-permissions-api** (Fabric) or the **NeoForge / Forge PermissionAPI**. Without a permissions mod, **OP level 2** is required.
