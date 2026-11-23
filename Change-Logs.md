# Change Logs & Retention

## Release notes

### 3.0.0-beta-1 (BETA / pre-release)

Download: https://github.com/Happyuky7/SEPARE-WORLD-ITEMS/releases/tag/3.0.0-beta-1

> Pre-release. 2.0.1 remains the stable version. Back up `plugins/SepareWorldItems/` before updating from 2.x.

- Multi-platform rewrite: one shared core (config, storage, backups, langs, group switching) used by the plugin and the mods.
- Plugin: three jars by Java level: `-java8` (1.8.8 - 1.16.5), `-java17` (1.17 - 1.20.4), `-java21` (1.20.5 - 26.x). Folia still supported.
- WorldGuard regions: WorldGuard 6 (1.8.8 - 1.12.2) and WorldGuard 7 (1.13 - 26.x).
- New server-side mods: Fabric 1.12.2 (Legacy Fabric) - 26.3, NeoForge and Forge 1.21.1 - 26.3. See [Mods](Mods).
- Mod integrations: Curios, Trinkets, Accessories (slots per group), YAWP, Flan, Open Parties and Claims (region/claim groups), Create and other content mods (items kept untouched).
- Storage: YAML, SQLite, MySQL, MariaDB, MongoDB and Redis on every platform (drivers bundled).
- Updated bundled libraries: sqlite-jdbc 3.54.1.0, mariadb-java-client 3.5.11, mysql-connector-j 9.7.0, MongoDB driver 5.15.0, commons-pool2 2.13.1, org.json 20260814. The Java 8 plugin jar bundles HikariCP 4.0.3 (HikariCP 5+ needs Java 11).
- `config.yml` version 3.0.0: 2.0.0 configs are upgraded automatically (same keys).
- New developer API `com.github.happyuky7.swi.api` (plugin + mods): events, group context, async data reads, custom data sections. The old Bukkit API keeps working. See [API](API).
- Languages: new `mod:` keys for mod messages (en_US, es_ES).
- Every platform has an in-game self test; all tested versions passed.

---


Change-logs record snapshots of saved player data for auditing.

## Config

```yml
settings:
  change-logs:
    enabled: true
    retention-days: 30
    include-payload: true
    capture-all-data: true

    yaml:
      enabled: false
      recommended-max-players: 50

    sqlite:
      confirmed: false
```

## Retention

- Minimum retention enforced: 30 days.
- Cleanup runs best-effort in the background.

## SQLite confirmation

To enable change-logs on SQLite you must confirm:

```yml
settings:
  change-logs:
    sqlite:
      confirmed: true
```
