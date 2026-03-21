# Config

All settings are in `plugins/SepareWorldItems/config.yml`.

If the plugin prints that your config is outdated, delete `config.yml`, restart once to regenerate it, then re-apply your changes.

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
