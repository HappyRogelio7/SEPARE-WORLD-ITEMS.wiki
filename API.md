# API (BETA)

SepareWorldItems provides a public API for other plugins.

Status: **BETA** — method names may change between dev builds.

## What the API can do

- Resolve the player’s effective group (WorldGuard region group if applicable, otherwise world group)
- Read a saved player snapshot (inventory, ender chest, armor, etc.)
- Read the raw YAML config for a player snapshot

## Threading warning

Some API calls read from the plugin's active storage backend.

- For YAML/SQLite this can hit disk.
- For DB backends this can hit the database.

Avoid calling heavy reads frequently on the main thread. If you need to scan many players, do it async.

## Class: `SepareWorldItemsAPI`

### Resolve effective group

```java
String group = SepareWorldItemsAPI.getEffectiveGroup(player);
```

### Get current WorldGuard region (highest priority)

```java
String regionId = SepareWorldItemsAPI.getCurrentWorldGuardRegion(player); // may be null
```

### Read snapshots directly

```java
UUID uuid = player.getUniqueId();
var snap = SepareWorldItemsAPI.readWorldGroupSnapshot(uuid, "default");
var wgSnap = SepareWorldItemsAPI.readWorldGuardGroupSnapshot(uuid, "pvp_group");
```

### Fluent API

```java
var snap = SepareWorldItemsAPI.api()
	.getGroup("default")
	.getPlayer(player.getUniqueId())
	.getData();

var effective = SepareWorldItemsAPI.api()
	.getEffective(player)
	.getData();
```

## Class: `PlayerDataFilesAPI`

This API reads saved player data by group from the plugin's active storage backend.

File locations (only for file-based backends):

- `plugins/SepareWorldItems/groups/<group>/<name>-<uuid>.yml`
- `plugins/SepareWorldItems/worldguard/groups/<group>/<name>-<uuid>.yml`

### Read snapshot by UUID

```java
var snap = PlayerDataFilesAPI.readSnapshot(
	PlayerDataFilesAPI.StorageType.WORLD_GROUP,
	"default",
	player.getUniqueId()
);

if (snap != null) {
  ItemStack[] inv = snap.inventory();
  ItemStack[] ec = snap.enderChest();
}
```

### Read raw config

```java
FileConfiguration raw = PlayerDataFilesAPI.readRawConfig(
	PlayerDataFilesAPI.StorageType.WORLD_GROUP,
	"default",
	player.getUniqueId()
);
```

### Resolve UUID by player name

```java
UUID uuid = PlayerDataFilesAPI.resolveUuidByName(
	PlayerDataFilesAPI.StorageType.WORLD_GROUP,
	"default",
	"Notch"
);
```

## Depending on the plugin

SepareWorldItems is not published to Maven Central.

Common approaches:

- Compile against the plugin JAR as a local dependency.
- Use a soft-depend and check if the plugin is installed before calling the API.

At runtime, always check:

```java
if (Bukkit.getPluginManager().getPlugin("SepareWorldItems") == null) {
  return;
}
```