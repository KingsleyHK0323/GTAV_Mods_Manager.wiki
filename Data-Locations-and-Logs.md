# Data Locations and Logs

These folders are created next to the executable. If that location is read-only (for example
under `Program Files` without elevation), they are created under
`%LOCALAPPDATA%\GTAV_Mods_Manager` instead.

| Path | Contents |
|---|---|
| `backups\` | Timestamped backup sets created before any overwrite/deletion, each with a manifest used for rollback. |
| `backups\full\` | One-click full `mods\` folder backups (zip archives) — see [[Backup and Restore]]. |
| `disabled\` | Staging area holding the files of disabled mods — see [[Managing Installed Mods|Managing-Installed-Mods]]. |
| `logs\` | One log file per day (`app-YYYY-MM-DD.log`). |
| `installed_mods.json` | Your tracked mod records (install/uninstall history, editable details). |
| `settings.json` | Your preferences (install mode, update-check toggle, etc.). |
| `crash.log` | Written next to the executable only if a fatal error occurs. |
| `Localization\` | The tri-language JSON packs — see [[Getting Started]] → Switching language. |

None of this data leaves your machine. See [[Safety Model]] for the rules governing what gets
written where.
