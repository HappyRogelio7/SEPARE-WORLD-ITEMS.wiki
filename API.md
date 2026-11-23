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

---

## Version 3 API (3.0.0-beta-1, BETA)

One API for the Bukkit plugin **and** the mods: package `com.github.happyuky7.swi.api` (Java 8+, no platform dependency). Your code works the same on every platform; only the player type changes (`org.bukkit.entity.Player` or `ServerPlayer`).

The older Bukkit-only API above (`com.github.happyuky7.separeWorldItems.api`) keeps working on the plugin.

### Dependency

Install the API into your local Maven repository:

```bash
git clone https://github.com/Happyuky7/SEPARE-WORLD-ITEMS.git
cd SEPARE-WORLD-ITEMS/Code && ./gradlew :api:publishToMavenLocal
```

Gradle (Kotlin DSL):

```kotlin
repositories { mavenLocal() }
dependencies {
    compileOnly("com.github.happyuky7:separeworlditems-api:3.0.0-beta-1")
    // Fabric mods: modCompileOnly(...) works too, the API has no Minecraft classes.
}
```

Maven:

```xml
<dependency>
    <groupId>com.github.happyuky7</groupId>
    <artifactId>separeworlditems-api</artifactId>
    <version>3.0.0-beta-1</version>
    <scope>provided</scope>
</dependency>
```

Do not install the API jar on a server. Declare the dependency so SepareWorldItems loads first: `depend: [SepareWorldItems]` (or `softdepend`) in `plugin.yml`, `"depends": {"separeworlditems": "*"}` (or `suggests`) in `fabric.mod.json`.

### Usage

```java
SepareWorldItemsApi api = SepareWorldItems.get();          // or getIfLoaded() when optional

// Events (always on the server thread)
api.events().subscribe(GroupSwitchPreEvent.class, e -> {
    if (e.to().group().equals("pvp") && isInCombat(e.playerUuid())) e.setCancelled(true); // keeps current items
});
api.events().subscribe(GroupSwitchPostEvent.class, e -> log(e.playerName() + " " + e.from() + " -> " + e.to()));

// Where is a player?
GroupContext ctx = api.groups().currentContext(player.getUniqueId());

// Read saved data of any group (async, works with every storage backend)
api.playerData().load(uuid, GroupContext.world("survival"))
        .thenAccept(snapshot -> snapshot.ifPresent(s -> System.out.println(s.expLevel())));

// Save your own data per group (mana, skills, backpacks...)
api.sections().register(new DataSection<Player>() {          // ServerPlayer on mods
    public String id() { return "myplugin:mana"; }
    public Class<Player> playerType() { return Player.class; }
    public void save(Player p, DataNode out) { out.set("value", Mana.get(p)); }
    public void load(Player p, DataNode in) { Mana.set(p, in.getDouble("value", 0)); }
    public void clear(Player p) { Mana.set(p, 0); }
});
```

Server owners can toggle your section like the built-in ones: `settings.options.saves."myplugin:mana": false`.

Events: `GroupSwitchPreEvent` (cancellable), `GroupSwitchPostEvent`, `PlayerDataLoadEvent`, `PlayerDataSaveEvent`.
