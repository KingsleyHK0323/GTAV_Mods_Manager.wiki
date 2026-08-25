# SP → FiveM Converter

**What it is.** An engine that converts GTA V **single-player asset mods** into a **FiveM
server resource** — a folder with a generated `fxmanifest.lua`, a `stream/` folder for assets,
and a `common/` folder for metadata.

**What it can convert.** Streamable asset mods: add-on vehicles, peds/clothing, weapons, and
maps. These are made of RAGE resource files (`.yft`, `.ytd`, `.ydd`, `.ymap`, `.ytyp`, …) plus
`.meta` files, which FiveM can load directly.

**What it cannot convert.** Scripts. ScriptHookV plugins (`.asi`), ScriptHookVDotNet/.NET
scripts (`.dll`, `.cs`), Lua scripts (`.lua`), and Menyoo saves (`.xml`) use a completely
different runtime and are not allowed on FiveM. The converter **detects, lists, and excludes**
them — it never silently drops them — and tells you they must be rewritten by hand for the
FiveM (CitizenFX) API.

## How to use it

1. Go to **SP → FiveM**.
2. Click **Select Source** and choose the single-player mod folder. The app analyzes it
   immediately and shows a preview (read-only — nothing is written yet).
3. Review the **Summary**, the `data_file` mappings, any **Scripts** that can't be converted,
   any **Warnings**, and the `fxmanifest.lua` preview.
4. Optionally edit the **FiveM resource name** (it is sanitized to a FiveM-safe name).
5. Click **Select Output** and choose where to write the resource.
6. Click **Convert to FiveM**. Analysis and conversion run in the background with a progress
   bar and a **Cancel** button — large `.rpf` archives no longer freeze the window. The new
   resource folder opens in Explorer when done.

## Reading `.rpf` archives

Many add-on mods ship as a single `dlc.rpf`. The converter can read **unencrypted** `.rpf`
archives (the "open" format produced by OpenIV/CodeWalker) directly: it unpacks them into a
private temp folder, inflates compressed entries, rebuilds the on-disk resource header (`RSC7`)
for stream assets, and unpacks **nested** `.rpf` archives too (for example a `vehicles.rpf`
inside `dlc.rpf`). The unpacked contents — including any `content.xml` — are then converted
exactly like loose files, so you usually don't need to extract anything by hand first.

**Encrypted** archives (the standard AES/NG protection used by the game's own `.rpf` files)
cannot be read — this tool deliberately does not include GTA V's decryption keys. When one is
detected, an **Open OpenIV** button appears: it launches OpenIV directly if it's installed, or
opens the OpenIV website if it isn't, so you can extract the archive and convert again.

## Accuracy

If the mod includes a `content.xml` (the add-on DLC packaging file), the converter reads the
exact `data_file` types from it. Otherwise it infers types from well-known file names
(`vehicles.meta` → `VEHICLE_METADATA_FILE`, `handling.meta` → `HANDLING_FILE`, etc.). `.ytyp`
files automatically get a `DLC_ITYP_REQUEST` line. Any unrecognized `.meta` is still copied and
listed in the manifest with a `TODO` so you can set its type by hand. Vehicle spawn name(s)
read from `vehicles.meta` are shown in the manifest header and the report.

## Output

Inside the output folder you get `<resource>/fxmanifest.lua`, `<resource>/stream/…`,
`<resource>/common/…`, and a `CONVERSION_REPORT.txt` summarizing everything — including tracing
every copied file back to its source (e.g. the path inside an unpacked `.rpf`) — and listing
next steps (copy to `resources/`, add `ensure <resource>` to `server.cfg`, verify, start the
server). If the mod contains audio (`.awc/.rel/.dat`), those files are copied to
`<resource>/audio/` with commented `data_file` template lines in the manifest for you to
complete (FiveM audio needs manual setup).

## Safety

The source mod is only ever read. Unencrypted `.rpf` archives are unpacked into a private temp
folder (never the source or game directory). The resource is written to a brand-new folder you
choose. The converter never touches your GTA V install and never deletes anything, and it never
ships or uses GTA V's proprietary encryption keys.

## Troubleshooting

- *"No convertible assets found"* — the folder has only scripts, documents, or an encrypted
  `.rpf`.
- *Encrypted `.rpf` warning* — the archive is AES/NG-encrypted; use the **Open OpenIV** button,
  extract it, then convert again. (Unencrypted `.rpf` archives are unpacked automatically.)
- *`.rpf` could not be read* — the archive is corrupt or an unsupported variant; it was skipped.
- *A `data_file` line says `????`* — that `.meta` wasn't recognized; set its type manually.
