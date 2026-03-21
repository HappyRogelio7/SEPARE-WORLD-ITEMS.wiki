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