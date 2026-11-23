# Commands

Main command:

- `/separeworlditems`

Aliases:

- `/swi`
- `/separeitems`

## Subcommands

- `/swi reload` — reload config + language
- `/swi backup` — create a manual backup zip
- `/swi backupforce` — critical: force a backup (requires confirmation)
- `/swi migrate <from> <to> [overwrite]` — critical: migrate storage backend (requires confirmation)
- `/swi confirm <code>` — confirm a pending critical command
- `/swi cancel` — cancel a pending confirmation

## Confirmation workflow (confirm / cancel)

Some commands require confirmation to reduce accidents:

1. Run a critical command (example: `/swi migrate YAML MYSQL false`)
2. The plugin prints a confirmation code.
3. Confirm within ~30 seconds: `/swi confirm <code>`
4. Or cancel: `/swi cancel`

See also: [Permissions](Permissions)

## Version 3 (3.0.0-beta-1, BETA)

- **Plugin:** same commands as above (`reload`, `backup`, `backupforce`, `migrate`, `confirm`, `cancel`).
- **Mods (Fabric / NeoForge / Forge):** only these subcommands:
  - `/swi` — version, loader, storage and groups
  - `/swi group [player]` — show the current group of a player
  - `/swi reload` — reload config + language
  - `/swi backup` — create a manual backup zip

The mods have no `migrate` / `backupforce` / `confirm` / `cancel`. See [Mods](Mods).
