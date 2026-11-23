# Troubleshooting

## Config outdated

- Delete `plugins/SepareWorldItems/config.yml`
- Restart the server
- Re-apply settings

## WorldGuard regions don’t switch

- Ensure `integrations.worldguard.enabled: true`
- Ensure the region is configured under `worldguard-regions.regions`
- Names are case-sensitive

## Using MySQL/MariaDB/MongoDB/Redis

These backends are BETA in 2.0.0.

- Keep backups enabled
- Test thoroughly before production

## Version 3 (3.0.0-beta-1, BETA)

### Plugin does not enable / `UnsupportedClassVersionError`

You installed the wrong jar for your Java version. Use `-java8` (1.8.8 - 1.16.5), `-java17` (1.17 - 1.20.4) or `-java21` (1.20.5 - 26.x). Install only one. See [Installation](Installation).

### Mod does not load

- Use the jar for your exact loader and Minecraft version.
- Fabric needs Fabric API; 1.12.2 needs Legacy Fabric API.

### Mod refuses to load records written by the plugin

Mods store items as SNBT and the plugin in Bukkit format. A mod server and a plugin server must not share the same database. The mod refuses (instead of losing items) when it finds plugin records. Use a separate database for the mod server.

### Items missing after switching to a group with fewer accessory slots

They are not deleted: items that do not fit (Curios / Trinkets / Accessories) are given back to the player.

### Mod integration not working

Integrations are only active when that mod is installed. An incompatible mod version disables only that integration, with a warning in the console. For YAWP / Flan / Open Parties and Claims, set `regions.enabled: true`. See [Mods](Mods).

### Reporting v3 bugs

Include: platform (plugin jar variant or loader), Minecraft version, `3.0.0-beta-1`, storage type, installed integrations and full logs.
