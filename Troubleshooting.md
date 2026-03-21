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
