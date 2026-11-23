# Config

All settings are in `plugins/SepareWorldItems/config.yml`.

If the plugin prints that your config is outdated, delete `config.yml`, restart once to regenerate it, then re-apply your changes.

> **3.0.0-beta-1 (BETA):** the config format is `config-version: 3.0.0`. A 2.0.0 `config.yml` is upgraded automatically (same keys). Mods use `config/separeworlditems/config.yml`. See [Version 3](#version-3-300-beta-1-beta) below.

## Language

```yml
settings:
  langs:
    autoDownload: true
    lang: "en_US"
```

## World groups (core feature)

Define group names:

```yml
groups:
  - default
  - otherworldgroup
```

Map each world to a group:

```yml
worlds:
  world: default
  world_nether: otherworldgroup
  world_the_end: default
```

## Default group fallback

```yml
settings:
  options:
    default-group:
      enabled: true
      group: default
```

## Save toggles

Enable/disable which parts of the player state are stored:

```yml
settings:
  options:
    saves:
      inventory: true
      enderchest: true
      gamemode: true
      exp: true
      potion-effects: true
      food-level: true
      off-hand: true
      flying: true
      fly-speed: true
      health: true
```

## Storage backend

Configured under `storage.type`. See: [Storage Backends](Storage-Backends)

## WorldGuard

Enable in config:

```yml
integrations:
  worldguard:
    enabled: true
```

Then configure `worldguard-regions:`. See: [WorldGuard Regions](WorldGuard-Regions)

## Change-logs

Configured in `settings.change-logs`. See: [Change Logs & Retention](Change-Logs)

## Backups

Configured in `settings.backups`. See: [Migrations & Backups](Migrations-and-Backups)

## Version 3 (3.0.0-beta-1, BETA)

New / changed keys in the plugin `config.yml`:

```yml
settings:
  debug: false                  # extra log output
  auto-configure-worlds: false  # add unlisted worlds to the default group automatically
  options:
    saves:
      # Data added by other plugins/mods through the API uses its section id:
      # "myplugin:mana": false
    # Per-group overrides of "saves" (keys here win over the global value for that group)
    saves-per-group: {}
  health-options:
    type: BUKKIT                # BUKKIT | CUSTOM | AURA_SKILLS
```

- `integrations.worldguard` supports WorldGuard 6.1 / 6.2 (1.8.8 - 1.12.2) and WorldGuard 7.x (1.13 - 26.x).

### Mods (Fabric / NeoForge / Forge)

- File: `config/separeworlditems/config.yml` (same keys as the plugin).
- `worlds:` uses dimension ids, e.g. `"minecraft:the_nether": otherworldgroup`.
- `health-options.type`: `VANILLA` (default, `BUKKIT` accepted as alias) or `CUSTOM`.
- Extra toggles: `settings.options.saves.curios`, `trinkets`, `accessories`.
- Region/claim groups (YAWP, Flan, Open Parties and Claims) under `regions:`.

Full details: [Mods](Mods).
