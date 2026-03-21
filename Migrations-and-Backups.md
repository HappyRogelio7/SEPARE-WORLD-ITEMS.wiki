# Migrations & Backups

## Automatic backups

```yml
settings:
  backups:
    enabled: true
    interval: 1
    interval-type: d
    max-backups: 25

    remote-snapshot:
      enabled: false
```

- Backups are stored under `plugins/SepareWorldItems/backups/`.
- `remote-snapshot.enabled` exports YAML snapshots for remote backends into the backup zip (can be heavy).

## Manual backup

- `/swi backup`

## Force backup (critical)

- `/swi backupforce` (requires confirmation)

## Startup migration (Any → Any)

```yml
storage:
  type: MYSQL
  migration:
    enabled: true
    from: YAML
    overwrite: false
```

## Command migration (critical)

- `/swi migrate <from> <to> [overwrite]` (requires confirmation)

Recommendation: always create a backup before migrating.
