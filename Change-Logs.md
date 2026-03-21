# Change Logs & Retention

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
