# Storage Backends

Configured in `storage.type`.

Supported values:

- `YAML` (default)
- `SQLITE`
- `MYSQL` *(BETA)*
- `MARIADB` *(BETA)*
- `MONGODB` *(BETA)*
- `REDIS` *(BETA)*

## Safety

- YAML and SQLite are the most stable.
- MySQL/MariaDB/MongoDB/Redis are BETA in 2.0.0.
- Using WorldGuard regions + a BETA backend is experimental.

## YAML

```yml
storage:
  type: YAML
```

## SQLite

```yml
storage:
  type: SQLITE
  sqlite:
    file: "separeworlditems.sqlite"
```

## MySQL / MariaDB (SQL)

Option 1: JDBC URL

```yml
storage:
  type: MYSQL
  sql:
    jdbc-url: "jdbc:mysql://localhost:3306/separeworlditems?useSSL=false"
    username: "root"
    password: "password"
```

Option 2: Host + Port + Database

```yml
storage:
  type: MYSQL
  sql:
    host: "127.0.0.1"
    port: 3306
    database: "separeworlditems"
    parameters: "useSSL=false"
    username: "root"
    password: "password"
```

## MongoDB

```yml
storage:
  type: MONGODB
  mongodb:
    uri: "mongodb://localhost:27017"
    database: "separeworlditems"
    collection: "player_data"
    logs-collection: "change_logs"
```

## Redis

```yml
storage:
  type: REDIS
  redis:
    uri: "redis://localhost:6379"
    key-prefix: "swi"
```

## Version 3 (3.0.0-beta-1, BETA)

- Same backends and keys on the plugin **and** the mods (drivers bundled in every jar).
- Mods: YAML data and the SQLite file live in `<world save>/separeworlditems/`. Changing `storage.type` on a mod requires a restart and data is **not** migrated automatically.
- Mods use the same SQL tables / MongoDB documents / Redis keys as the plugin, **but items are stored in a different format** (mods: SNBT, plugin: Bukkit).

> **Do not share a database between a mod server and a plugin server.** The mod refuses to load plugin records instead of losing items.
