> **Current as of:** Ultrahand Overlay v2.6.5

This page covers **UltraScript**, the command language Ultrahand packages are written in. It lists every command, check and placeholder, and explains how a script actually runs. For package layout, menu sections, command headers, hooks and `config.ini`, see the [Package Reference](https://github.com/ppkantorski/Ultrahand-Overlay/wiki/Package-Reference).

---

## Contents

1. [How a Script Runs](#how-a-script-runs)
2. [Paths and Wildcards](#paths-and-wildcards)
3. [File Commands](#file-commands)
4. [INI Commands](#ini-commands)
5. [JSON Commands](#json-commands)
6. [Hex Editing Commands](#hex-editing-commands)
7. [Mod Conversion Commands](#mod-conversion-commands)
8. [Checks](#checks)
9. [System Commands](#system-commands)
10. [Notifications](#notifications)
11. [Menu and Navigation Commands](#menu-and-navigation-commands)
12. [Logging and Cache](#logging-and-cache)
13. [Placeholders](#placeholders)
14. [Removed and Renamed Since v2.4.1](#removed-and-renamed-since-v241)

---

## How a Script Runs

A script is the list of lines under a `[Section]` in a package file. When the item is activated, Ultrahand resolves placeholders and runs the lines from top to bottom on a background thread.

### Line rules

- One command per line. Lines can be up to 1023 characters long.
- Arguments are separated by spaces or tabs. Wrap an argument in `'single'` or `"double"` quotes to keep spaces inside it. There are no escape characters, so a quoted argument simply ends at the next matching quote.
- A lone `=` between arguments is ignored. That is what makes table rows like `'Label' = 'Value'` work.
- A line that starts with `#` in the first column is a comment.
- A line that starts with `;` is a header. Headers Ultrahand doesn't recognize are ignored, so `;` also works as a comment inside a section.
- Placeholders are resolved per argument. If a placeholder contains spaces (for example `{timestamp(%Y-%m-%d %H:%M)}`), quote the whole argument, or leave the spaces out.

### Results: success and failure

Every run ends with a result. Ultrahand shows a check mark on success and a red X on failure.

- The result starts as success.
- A command that fails marks the result as failed. Outside a `try:` block, the remaining lines **still run**.
- Checks (see [Checks](#checks)) set the result both ways, so a passing check after a failure turns the result back into success.
- `force_failure` marks the result as failed on purpose.

Not every command reports failure. These do:

| Can fail | When |
|---|---|
| `download`, `download-no-retry` | The file could not be downloaded. |
| `unzip` | The archive could not be extracted. |
| `exec` | The executed section failed, or the second argument isn't an `.ini` path. |
| `open` | The overlay file doesn't exist. |
| `reboot boot`, `reboot ini`, `reboot <payload>` | The target couldn't be set up. |
| `module`, `ipc-exec`, `ntp-sync`, `set-region`, `hibernate` | The system call failed. |
| `airplane` | The argument isn't `on` or `off`, or the system call failed. |
| `set-ini-val-matching-key`, `remove-ini-key-matching-key` | The INI file doesn't exist. |
| `set-footer` | The text contains `null`. |
| `pchtxt2ips`, `pchtxt2cheat` | The conversion failed. |
| All [checks](#checks) | The condition is false. |
| `force_failure` | Always. |

File, INI, JSON and hex edits do **not** report failure. For example, `copy` of a file that doesn't exist does nothing and the script carries on as a success. If a later step depends on a file being there, check it with `path_exists`.

### `try:` blocks

`try:` lets you write fallbacks: try one way, and if it fails, try the next.

- Lines before the first `try:` always run.
- At each `try:` the result is reset to success.
- Inside a block, once a command fails, the rest of that block is skipped.
- When the next `try:` is reached, if the block before it **succeeded**, the script stops there with success. If it failed, the next block runs.
- There is no way to close a block, so everything after the last `try:` belongs to that block.

```ini
[Install Mod]
try:
path_exists /atmosphere/contents/0100000000001000/exefs.nsp
copy ./mods/a/ /atmosphere/contents/0100000000001000/
set-footer 'Installed (A)'
try:
copy ./mods/b/ /atmosphere/contents/0100000000001000/
set-footer 'Installed (B)'
```

If the first file exists, mod A is installed and the script ends. If not, the first block is skipped and mod B is installed.

### `erista:` and `mariko:`

Everything after `erista:` runs only on Erista (original V1) units. Everything after `mariko:` runs only on Mariko units. A section stays active until the other label appears; there is no label that switches back to "both", so put shared commands first.

```ini
[Copy Firmware Patch]
copy ./common/config.ini /config/mytool/config.ini
erista:
copy ./erista/patch.bin /config/mytool/patch.bin
mariko:
copy ./mariko/patch.bin /config/mytool/patch.bin
```

### `on:` and `off:`

Used in toggles (`;mode=toggle`). Lines after `on:` run when the toggle is switched on, lines after `off:` when it's switched off. Lines before either label run in both cases.

```ini
[Auto Brightness]
;mode=toggle
on:
backlight auto on
off:
backlight auto off
```

---

## Paths and Wildcards

- Paths start at the root of the SD card: `/atmosphere/contents/`.
- `./` is the folder of the package file being run. `../` goes up from there.
- A path that ends in `/` is a folder.
- `*` matches any part of a name. Several `*` can be used across folder levels, for example `/switch/.packages/*/package.ini`.
- `delete` and `move` refuse dangerous patterns (such as `**`, or a pattern that resolves to something like `null*`).

### List and filter options

`copy`, `move` and `delete` accept these extra options:

| Option | Meaning |
|---|---|
| `-src <file>` | Text file with one source path per line. |
| `-dest <file>` | Text file with one destination path per line, paired line by line with `-src`. `delete` only needs `-src`. |
| `-filter <file>` | Text file of paths to skip. Works with wildcards and with `-src`. |
| `-log_src <file>` | Write each source path that was processed to this file. |
| `-log_dest <file>` | Write each destination path that was written to this file. |
| `-copy_filter <file>` | `move` with `-src`/`-dest` only: paths in this file are copied instead of moved. Alias `-cp_filter`. |

```ini
copy -src ./lists/sources.txt -dest ./lists/targets.txt
delete /atmosphere/contents/*/exefs.nsp -filter ./keep.txt
```

### Protected Atmosphère files

`atmosphere/package3` and `atmosphere/stratosphere.romfs` can't be replaced while the system is running. When `copy`, `move` or `unzip` writes one of them, Ultrahand saves it as `<name>.ultra` instead. The next `reboot` sees the staged file and boots the Ultrahand updater payload, which puts the files in place before booting. The payload is downloaded automatically if it's missing.

---

## File Commands

### `copy` / `cp`

Copies a file or folder. Folders are copied with their contents. Supports wildcards and all [list options](#list-and-filter-options).

```
copy <SOURCE> <DESTINATION>
```

With a wildcard source, every match is copied into the destination, so the destination should be a folder ending in `/`. Wildcards also work with `-filter`, `-log_src` and `-log_dest`.

> **Note:** Wildcard sources work in `copy` from v2.6.3. In v2.6.2 and earlier they're skipped without an error; use a folder copy, a `-src` list or `mirror_copy` there.

### `move` / `mv` / `rename`

Moves or renames a file or folder. Supports wildcards and all [list options](#list-and-filter-options).

```
move <SOURCE> <DESTINATION>
```

### `delete` / `del`

Deletes a file or folder. Supports wildcards, `-src`, `-filter` and `-log_src`.

```
delete <PATH>
```

### `mkdir` / `make`

Creates a folder, including any missing parent folders.

```
mkdir <FOLDER>
```

### `touch`

Creates an empty file if it doesn't exist yet. Missing parent folders are created.

```
touch <FILE>
```

### `mirror_copy` / `mirror_cp`

Copies every file from a source folder into the destination, keeping the same relative paths. The destination defaults to the SD root. The source can be a wildcard pattern of folders.

```
mirror_copy <SOURCE_FOLDER> [DESTINATION]
```

Example: `mirror_copy ./sd/` copies `./sd/atmosphere/config/system_settings.ini` to `/atmosphere/config/system_settings.ini`.

### `mirror_delete` / `mirror_del`

The reverse of `mirror_copy`: for every file in the source folder, deletes the file at the same relative path in the destination (SD root by default). Handy for uninstalling something that was installed with `mirror_copy`.

```
mirror_delete <SOURCE_FOLDER> [DESTINATION]
```

The `mirror-copy` / `mirror-delete` spellings also work.

### `download`

Downloads a file. If the destination ends in `/`, the file is saved in that folder under its name from the URL. Up to three attempts are made.

```
download <URL> <DESTINATION>
```

The first download after Ultrahand starts syncs the clock with `pool.ntp.org`, because a wrong clock makes HTTPS fail. This can be turned off with `NTP Sync Downloads` in `Settings > Miscellaneous`.

### `download-no-retry`

Same as `download`, with a single attempt.

### `unzip`

Extracts a ZIP archive into a folder, keeping its folder structure.

```
unzip <ZIP_FILE> <DESTINATION_FOLDER>
```

### `compare`

Writes to `<OUTPUT>` the paths that appear in both inputs. Each input can be a text file (one path per line) or a wildcard pattern.

```
compare <PATH_OR_LIST_1> <PATH_OR_LIST_2> <OUTPUT_FILE>
```

### `flag`

For every file or folder matched by the pattern, creates an empty file with the same name in the output folder.

```
flag <WILDCARD_PATTERN> <OUTPUT_FOLDER>
```

### `dot-clean`

Removes macOS metadata (`._*` files and `.DS_Store`) from a folder and everything inside it.

```
dot-clean <FOLDER>
```

---

## INI Commands

INI files are created if they don't exist. Values are written as `key=value`.

| Command | Usage | What it does |
|---|---|---|
| `set-ini-val` / `set-ini-value` | `set-ini-val <FILE> <SECTION> <KEY> <VALUE>` | Sets a value, creating the section and key if needed. |
| `set-ini-key` | `set-ini-key <FILE> <SECTION> <KEY> <NEW_KEY>` | Renames a key. |
| `add-ini-section` | `add-ini-section <FILE> <SECTION>` | Adds an empty section. |
| `rename-ini-section` | `rename-ini-section <FILE> <SECTION> <NEW_NAME>` | Renames a section. |
| `remove-ini-section` | `remove-ini-section <FILE> <SECTION>` | Removes a section and its keys. |
| `remove-ini-key` | `remove-ini-key <FILE> <SECTION> <KEY>` | Removes a key. |
| `set-ini-val-matching-key` | `set-ini-val-matching-key <FILE> <MATCH_KEY> <KEY> <VALUE>` | In every section that contains `<MATCH_KEY>`, sets `<KEY>` to `<VALUE>`. An empty `''` match key means every section. |
| `remove-ini-key-matching-key` | `remove-ini-key-matching-key <FILE> <MATCH_KEY> <KEY>` | In every section that contains `<MATCH_KEY>`, removes `<KEY>`. |

```ini
set-ini-val /atmosphere/config/system_settings.ini atmosphere enable_dns_mitm u8!0x1
```

---

## JSON Commands

| Command | Usage | What it does |
|---|---|---|
| `set-json-val` / `set-json-value` | `set-json-val <FILE> <KEY> <VALUE>` | Sets a top-level value. Everything after the key is the value, spaces included. |
| `set-json-key` | `set-json-key <FILE> <KEY> <NEW_KEY>` | Renames a top-level key. |

To read JSON, see [`{json(...)}` and `{json_file(...)}`](#data-placeholders).

---

## Hex Editing Commands

Offsets are decimal unless noted. Hex data is written as pairs of hex digits (`1F00A2`). `[OCCURRENCE]` is 1 for the first match, 2 for the second, and so on. Leaving it out, or using `0`, changes every match.

### `hex-by-offset`

Writes hex data at a fixed offset.

```
hex-by-offset <FILE> <OFFSET> <HEX_DATA>
```

### `hex-by-swap`

Replaces one hex sequence with another.

```
hex-by-swap <FILE> <FIND_HEX> <REPLACE_HEX> [OCCURRENCE]
```

### `hex-by-string`

Replaces one text string with another. If the replacement is shorter, it's padded with zero bytes to the same length.

```
hex-by-string <FILE> <FIND_TEXT> <REPLACE_TEXT> [OCCURRENCE]
```

### `hex-by-decimal` / `hex-by-rdecimal`

Replaces one number with another. `hex-by-rdecimal` uses reversed (little-endian) byte order, which is what most game data uses.

```
hex-by-decimal <FILE> <FIND_NUMBER> <REPLACE_NUMBER> [BYTE_SIZE] [OCCURRENCE]
```

`BYTE_SIZE` is the width in bytes. It's worked out from the number when left out; set it when the value is `0` or when you need a fixed width. To give an occurrence you must also give `BYTE_SIZE`.

### `hex-by-custom-offset`

Finds a marker in the file, then writes hex data at an offset from the start of that marker. Uses the first match of the marker.

```
hex-by-custom-offset <FILE> <MARKER> <OFFSET> <HEX_DATA>
```

`<MARKER>` is plain text (`CUST`). To search for raw bytes instead, prefix it with `#` (`#43555354`). The offset is decimal and can be negative.

### `hex-by-custom-decimal-offset` / `hex-by-custom-rdecimal-offset`

Same as `hex-by-custom-offset`, but writes a number. The `rdecimal` form uses little-endian byte order.

```
hex-by-custom-decimal-offset <FILE> <MARKER> <OFFSET> <NUMBER> [BYTE_SIZE]
```

```ini
[Set Max FPS]
hex-by-custom-rdecimal-offset ./data.bin FPSC 4 60 2
```

Marker positions are cached per file to speed up repeated edits. `clear hex_sum_cache` resets that cache if the file changed in a way that moves the marker.

---

## Mod Conversion Commands

### `pchtxt2ips`

Converts a `.pchtxt` patch into an `.ips` file in the output folder.

```
pchtxt2ips <PCHTXT_FILE> <OUTPUT_FOLDER>
```

### `pchtxt2cheat`

Converts a `.pchtxt` patch into an Atmosphère cheat for the game named in the file. The cheat name defaults to one taken from the file.

```
pchtxt2cheat <PCHTXT_FILE> [CHEAT_NAME]
```

---

## Checks

Checks test something and set the result to success or failure. Put `!` in front of any check to invert it. They're used three ways:

- As a line in a script, usually inside a `try:` block.
- In `;visibility_condition=` to show or hide an item.
- In `;toggle_state_condition=` to decide whether a toggle shows ON.

| Check | Usage | True when |
|---|---|---|
| `path_exists` | `path_exists <PATH>` | The file or folder exists. |
| `matching_txt_line` | `matching_txt_line <FILE> <LINE...>` | The file has a line that is exactly `<LINE>`. Everything after the path is the line. |
| `matching_ini_val` | `matching_ini_val <FILE> <SECTION> <KEY> <VALUE...>` | The key's value equals `<VALUE>` exactly. Everything after the key is the value. |
| `matching_hex_val` | `matching_hex_val <FILE> <OFFSET> <HEX>` | The bytes at the offset match. The offset can be decimal or `0x` hex. |
| `matching_hex_val_custom` | `matching_hex_val_custom <FILE> <MARKER> <OFFSET> <HEX>` | The bytes at the offset from a text marker match. Finds the marker the same way `hex-by-custom-offset` does. The `#` raw-hex marker form works from v2.6.3. |
| `matching_val` | `matching_val <VALUE> <VALUE...>` | The two values are the same text, after placeholders. Everything after the first value is the second. New in v2.6.5. |
| `ipc_exists` | `ipc_exists <SERVICE>` | The system service is registered (for example `sysclk`). |
| `module_exists` | `module_exists <TITLE_ID>` | The sysmodule is installed under `/atmosphere/contents/`. |
| `module_is_active` | `module_is_active <TITLE_ID>` | The sysmodule is running. |

Title IDs can be written as 16 hex digits or with a `0x` prefix.

```ini
[Show Only If Installed]
;visibility_condition=module_exists 00FF0000636C6BFF
module stop 00FF0000636C6BFF

[Airplane Mode]
;mode=toggle
;toggle_state_condition=matching_val {airplane_state} on
on:
airplane on
off:
airplane off
```

---

## System Commands

### `reboot`

```
reboot                         Reboot normally
reboot hekate                  Reboot to the hekate menu (also HEKATE)
reboot UMS                     Reboot to hekate's USB mass storage mode
reboot boot <NAME_OR_INDEX>    Boot a [section] of /bootloader/hekate_ipl.ini
reboot ini <NAME_OR_INDEX>     Boot an entry from /bootloader/ini/
reboot <PAYLOAD_PATH>          Reboot to a payload .bin
reboot ovlloader               Reload nx-ovlloader (no console reboot)
```

- An entry can be given by name or by its position in the list, starting at 0.
- If the entry can't be found or set up, the command fails and the console doesn't reboot. A position past the end of the list is refused, and on Mariko only the first 15 hekate entries can be reached.
- On Mariko, payloads are booted through a small hekate ini that Ultrahand writes to `/bootloader/ini/`.
- Ultrahand stops all SD card activity before rebooting.
- If Atmosphère files are staged as `.ultra` (see [Protected Atmosphère files](#protected-atmosphère-files)), any reboot goes through the updater payload first.

### `shutdown`

```
shutdown                Power off the console
shutdown controllers    Disconnect all Bluetooth controllers
```

### `hibernate`

Puts the console to sleep, like pressing POWER. The script continues after the console wakes, so follow it with `exit` if Ultrahand should be closed by then.

```
hibernate
```

### `airplane`

Turns Airplane Mode on or off. It's the same switch as in System Settings. `{airplane_state}` reads it.

```
airplane on | off
```

### `backlight`

```
backlight on | off
backlight <0-100>
backlight auto on | auto off
```

### `volume`

Sets the system volume from `0` to `100`. It's the same volume the volume buttons and Quick Settings change, on the output in use (speaker, headphones, TV, USB or Bluetooth). It's kept after a reboot. `{volume}` reads it.

```
volume <0-100>
```

> **Note:** Up to v2.6.4, `volume` set the master volume (`0` to `150`). Packages that relied on that, including values over `100`, should use `master_volume` from v2.6.5.

### `master_volume`

Sets the master volume from `0` to `150`. This is a scale on top of the system volume, and values over `100` boost past the normal maximum. `{master_volume}` reads it.

```
master_volume <0-150>
```

The user's `Master Volume` setting in `Settings > Miscellaneous` decides where it applies:

| Setting | Effect |
|---|---|
| Both (default) | The master volume applies everywhere. |
| Handheld | Applies in handheld mode. While the sound plays on the TV, the master volume is held at 100%, and it returns when you undock. |
| Docked | The opposite of Handheld. |

`{master_volume}` keeps showing the user's level while it's held at 100%.

### `set-region`

Sets the system region. Takes effect after a reboot.

```
set-region JPN | USA | EUR | AUS | HTK | CHN
```

### `module`

Starts or stops a sysmodule by title ID.

```
module start <TITLE_ID>
module stop <TITLE_ID>
```

Ultrahand reads the module's `toolbox.json` (`requires_reboot`, plus an optional graceful stop service and command). Modules that require a reboot and have no graceful stop are refused rather than killed.

### `ipc-exec`

Sends a command with no arguments and no reply data to a system service. Succeeds when the service accepts it.

```
ipc-exec <SERVICE> <COMMAND_ID>
```

### `ntp-sync`

Syncs the console clock with an NTP server right away.

```
ntp-sync pool.ntp.org
```

### `exec`

Runs another section's commands as part of this script.

```
exec <SECTION>
exec <SECTION> <INI_FILE>
```

Without a file, the section is read from the package's `boot_package.ini`. With a file, the second argument must end in `.ini`, and `./` inside that section refers to the folder the ini is in. A failure inside the executed section fails this command, and an earlier failure is kept. If the file or section doesn't exist, nothing runs and the command doesn't fail.

### `open`

Launches another overlay, optionally with launch arguments.

```
open <OVERLAY_PATH> [ARGS...]
```

Pressing back out of the overlay returns to the same spot in the package. This makes it possible to write overlays that act as plugins for a package.

### `exit`

```
exit                 Close Ultrahand
exit to_overlays     Restart Ultrahand on the Overlays page
exit to_packages     Restart Ultrahand on the Packages page
exit package         Leave the package and return to the Packages page, with the cursor on it
exit ovlloader       Fully exit nx-ovlloader
```

---

## Notifications

### `notify` / `notification`

Shows a notification. Notifications queue up; how many can be on screen at once is set in Ultrahand's settings (up to 8).

```
notify <MESSAGE> [FONT_SIZE] [ALIGNMENT] [SPLIT] [DURATION_MS] [TITLE] [SHOW_TIME] [APP_ID]
```

The optional arguments are recognized by their value, in this order, so you can skip any of them:

| Argument | Accepted values | Default |
|---|---|---|
| `FONT_SIZE` | Number from 1 to 34 | 24 with a title, 26 without |
| `ALIGNMENT` | `left`, `center`, `right` | `left` with a title, `center` without |
| `SPLIT` | `word`, `char` | Automatic |
| `DURATION_MS` | Any number. `0` stays until dismissed; others are clamped to 500 to 30000 | 4000 |
| `TITLE` | Any text that isn't `true` or `false` | None |
| `SHOW_TIME` | `true`, `false` (shown next to the title) | `true` |
| `APP_ID` | Name of an icon in `/config/ultrahand/assets/notifications/` | None |

To give an icon without a title, pass `''` as the title.

```ini
notify 'Mod installed. Reboot to apply.'
notify 'Clock profile set' 3000 'sys-clk' false sysclk
```

### `notify-now` / `notification-now`

Same as `notify`, but shown immediately ahead of anything waiting. Default duration is 3000 ms.

### Notifications from other programs

Any homebrew or sysmodule can show a notification by writing a JSON file to:

```
/config/ultrahand/notifications/<APP_ID>-<UNIQUE>.notify
```

```json
{
  "text": "Download finished.",
  "title": "My App",
  "font_size": 24,
  "alignment": "left",
  "split_type": "word",
  "duration": 4000,
  "show_time": "true",
  "priority": 20,
  "silent": false,
  "live": true
}
```

- Only `text` is required.
- `"silent": true` shows the notification without its sound.
- `"live"` controls stale notifications. A notification that waited more than 3 seconds before a libultrahand overlay could show it (for example, while a non-libultrahand overlay was open) is deleted without being shown. This is on by default. Set `"live": false` to always show it, or `"live": <ms>` (500 to 60000) for a different grace period. Notifications that arrive while an overlay is running always queue and show as usual.
- The age is taken from the number after the `-` in the file name (`<APP_ID>-<TICK>.notify`, as written by libultrahand's `pushNotificationJson`), so clock changes don't affect it. Without one, the file's time is used.
- `font_size` is clamped to 8 to 48. `duration` follows the same rules as `notify`. Higher `priority` is shown first (default 20); ties go to the older file.
- The time shown is when the file was written.
- The icon is `/config/ultrahand/assets/notifications/<APP_ID>.rgba`, 50x50 RGBA.
- The user can block an app by creating `/config/ultrahand/flags/notifications/<APP_ID>.flag`.
- Don't put `-` in the app ID; the part before the first `-` is used as the ID.

---

## Menu and Navigation Commands

### `set-footer`

Sets the text on the right side of the item and saves it in the package's `config.ini`, so it's still there next time. Fails if the text contains `null`, which usually means a placeholder didn't resolve.

```
set-footer <TEXT>
set-footer 'Text with spaces'
```

Only the first argument is used, so quote text that has spaces in it.

### `refresh`

```
refresh              Rebuild the current page, cursor to the top
refresh theme        Reload the theme
refresh package      Reload the package file (picks up changes to it)
refresh wallpaper    Reload the wallpaper
refresh combos       Reload launch combos
```

### `refresh-to`

Rebuilds the page and moves the cursor to a named item.

```
refresh-to <ITEM_NAME> [FOOTER_VALUE] [EXACT]
```

`EXACT` is `true` by default. With `false`, the value only has to appear somewhere in the footer.

### `refresh-return`

Use inside a selection list (a `[*Item]` with a source). When the user backs out of the list, the package page is rebuilt and the cursor goes back to the item that opened it. Useful when a choice changes other items on that page.

### `back`

Goes back one menu, as if **B** was pressed.

---

## Logging and Cache

| Command | What it does |
|---|---|
| `logging` | Logs every command in this run, and any errors, to `log.txt` in the package folder. Logging can also be left on for a package with `use_logging=true` in its section of `/config/ultrahand/packages.ini`. |
| `clear log` | Deletes Ultrahand's main log, `/switch/.packages/log.txt`. |
| `clear hex_sum_cache` | Forgets cached marker positions used by the hex commands. |
| `force_failure` | Marks the run as failed. Useful to end a `try:` block on purpose. |

---

## Placeholders

Placeholders are written in braces and replaced right before a line runs. They can be nested: inner placeholders resolve first, and an outer placeholder waits until everything inside it has resolved.

```ini
set-footer {math({ini_file(Settings,level)}+1,true)}
```

A placeholder that can't be resolved becomes the text `null`. Use `{if_null(...)}` to catch that, and note that `set-footer` refuses text containing `null`.

### System information

| Placeholder | Value |
|---|---|
| `{ams_version}` | Atmosphère version, for example `1.9.4` |
| `{hos_version}` | Firmware version, for example `20.1.0` |
| `{hekate_version}` | hekate version (read from `/bootloader/update.bin` at startup) |
| `{ovlloader_version}` | nx-ovlloader version |
| `{ultrahand_version}` | Ultrahand version |
| `{package_version}` | The `;version=` of the current package |
| `{ovl_language}` | Ultrahand's language code, for example `en` or `zh-cn` |
| `{ram_vendor}`, `{ram_model}` | RAM chip vendor and model |
| `{ram_size_gb}` | `4` or `8` |
| `{cpu_speedo}`, `{cpu_iddq}` | CPU fuse values |
| `{gpu_speedo}`, `{gpu_iddq}` | GPU fuse values |
| `{soc_speedo}`, `{soc_iddq}` | SoC fuse values |
| `{title_id}` | Title ID of the running game, or `null` |
| `{build_id}` | Build ID of the running game, or `null` |
| `{local_ip}` | Console IP address |
| `{airplane_state}` | `on` or `off`, for Airplane Mode |
| `{volume}` | System volume, `0` to `100` (the master volume up to v2.6.4) |
| `{master_volume}` | Master volume, `0` to `150` |
| `{backlight}` | Screen brightness |
| `{ovl_version(<PATH>)}` | Version of any `.ovl` file |
| `{crc32(<PATH>)}` | CRC32 of a file |

### Data placeholders

These read from a source set earlier in the same script by a directive line. The directive itself does nothing visible; it only says where later placeholders read from. A directive can be set again further down to switch sources.

| Directive | Placeholder | Value |
|---|---|---|
| `ini_file <FILE>` | `{ini_file(<SECTION>,<KEY>)}` | A value from the INI |
| | `{ini_file(<N>)}` | Name of section number N (starting at 0) |
| `json_file <FILE>` | `{json_file(<PATH>)}` | A value from the JSON file |
| `json '<JSON>'` | `{json(<PATH>)}` | A value from inline JSON |
| `list_file <FILE>` | `{list_file(<N>)}` | Line N of a text file (starting at 0) |
| `list '(a, b, c)'` | `{list(<N>)}` | Item N of an inline list (starting at 0) |
| `hex_file <FILE>` | `{hex_file(<MARKER>,<OFFSET>,<LENGTH>)}` | `<LENGTH>` bytes as hex, at a decimal offset from a marker (text, or `#` raw hex from v2.6.3) |

A JSON path is a list of steps separated by commas. Each step is a key, an array index, or `field=value` to pick the first object in an array whose field equals that value (case sensitive). If a lookup misses and the JSON has a top-level `"null"` key, that value is used instead.

```ini
[Show Latest Release]
;mode=table
json_file ./release.json
'Version' = '{json_file(tag_name)}'
'First asset' = '{json_file(assets,0,name)}'
'Zip URL' = '{json_file(assets,name=update.zip,browser_download_url)}'
```

INI reads happen at the moment the line runs, so a `set-ini-val` earlier in the script is visible to a later `{ini_file(...)}`.

### Text and numbers

| Placeholder | Value |
|---|---|
| `{slice(<TEXT>,<START>,<END>)}` | Characters from START up to (not including) END, starting at 0 |
| `{split(<TEXT>,<DELIMITER>,<N>)}` | Part N after splitting, starting at 0 |
| `{length(<TEXT>)}` | Length, ignoring outer spaces |
| `{random(<LOW>,<HIGH>)}` | Random whole number, inclusive |
| `{math(<EXPR>)}` | Result of an expression, up to two decimals |
| `{math(<EXPR>,true)}` | Same, as a whole number |
| `{decimal_to_hex(<N>)}` | Number as hex |
| `{decimal_to_hex(<N>,<BYTES>)}` | Number as hex, padded to a byte width |
| `{hex_to_decimal(<HEX>)}` | Hex as a number |
| `{hex_to_rhex(<HEX>)}` | Hex with its byte order reversed |
| `{ascii_to_hex(<TEXT>)}` | Text as hex |
| `{base64_decode(<TEXT>)}` | Decoded Base64 |

`{math(...)}` supports `+ - * / %` (`%` on whole numbers). It works strictly left to right with no operator precedence, and parentheses aren't supported: `{math(2+3*4)}` gives `20`, not `14`. To control the order, nest calls: `{math(2+{math(3*4)})}`.

### Time

| Placeholder | Value |
|---|---|
| `{timestamp}` | Local date and time, `2026-11-29 18:30:05` |
| `{timestamp(<FORMAT>)}` | Local time in your own format |

Formats use the usual `strftime` codes (`%Y %m %d %H %M %S %p %a %b` and so on). `%f` adds milliseconds, with a `.` in front if there isn't one already. The result must be under 30 characters. Times follow the console's time zone.

### Conditions

These return one value or another depending on a test. The false value is optional; without it, the original value is returned.

| Placeholder | Returns the first value when |
|---|---|
| `{if_null(<V>,<IF_TRUE>[,<IF_FALSE>])}` | V is `null` |
| `{if_!null(<V>,<IF_TRUE>[,<IF_FALSE>])}` | V isn't `null` |
| `{if_==(<V>,<OTHER>,<IF_TRUE>[,<IF_FALSE>])}` | V equals OTHER exactly |
| `{if_!=(<V>,<OTHER>,<IF_TRUE>[,<IF_FALSE>])}` | V differs from OTHER |
| `{if_>(...)}`, `{if_<(...)}`, `{if_>=(...)}`, `{if_<=(...)}` | Numeric comparison when both are numbers, otherwise text comparison |
| `{if_version_>(...)}`, `{if_version_<(...)}`, `{if_version_>=(...)}`, `{if_version_<=(...)}` | Version comparison, so `1.10.0` is greater than `1.9.2` |

```ini
set-footer {if_version_>=({ams_version},1.8.0,Supported,Update Atmosphère)}
```

### Selection placeholders

Inside a selection list (an item with a `*_source` line), these refer to the entry the user picked:

| Placeholder | Value |
|---|---|
| `{file_source}` | The picked entry. With `file_source` this is the full path. |
| `{file_name}` | Name of the picked file, without extension (folders keep their full name) |
| `{folder_name}` | Name of the folder the picked file is in |
| `{index}` | Position of the picked entry, starting at 0 |
| `{list_source(*)}` | The picked item from `list_source` |
| `{list_file_source(*)}` | The picked line from `list_file_source` |
| `{ini_file_source(*)}` | The picked section name from `ini_file_source` |
| `{json_source(*,<KEY>)}` | A field of the picked object from `json_source` |
| `{json_file_source(*,<KEY>)}` | A field of the picked object from `json_file_source` |

The `*` stands for the picked entry's position. For list sources the value inside the parentheses is always replaced by the picked entry, so use `*`.

### Trackbar placeholders

| Placeholder | Value |
|---|---|
| `{value}` | The trackbar's value. For a named step trackbar, the label of the current step. |
| `{index}` | Named step trackbar only: the position of the current step, starting at 0 |

### Symbols

These draw button and icon glyphs in item names, footers, tables and notifications.

| Placeholder | Glyph |
|---|---|
| `{A}` `{B}` `{X}` `{Y}` | Face buttons |
| `{L}` `{R}` `{ZL}` `{ZR}` | Shoulder buttons |
| `{DUP}` `{DDOWN}` `{DLEFT}` `{DRIGHT}` | D-pad |
| `{LS}` `{RS}` | Stick clicks |
| `{PLUS}` `{MINUS}` | Plus and minus |
| `{HOME}` `{CAPTURE}` `{POWER}` | System buttons |
| `{UP_ARROW}` `{DOWN_ARROW}` `{LEFT_ARROW}` `{RIGHT_ARROW}` | Arrows |
| `{RIGHT_UP_ARROW}` `{RIGHT_DOWN_ARROW}` `{LEFT_UP_ARROW}` `{LEFT_DOWN_ARROW}` | Diagonal arrows |
| `{REFRESH_SYMBOL}` `{WARNING_SYMBOL}` `{INFO_SYMBOL}` | Icons |
| `{VOLUME}` `{BRIGHTNESS}` | Speaker and sun icons, for track bar `;icon=` (new in v2.6.5) |
| `{DIVIDER_SYMBOL}` | The divider used between name parts |

---

## Removed and Renamed Since v2.4.1

| Old | Now |
|---|---|
| `exit overlays` | `exit to_overlays` |
| `exit packages` | `exit to_packages` |
| `hex-by-pattern` | Removed. Use `hex-by-swap` or `hex-by-custom-offset`. |
| `home-press`, `home-hold` | Added after v2.4.1, removed in v2.6.0 (replaced by the `Home Shortcut` setting). They no longer press HOME. |
| `;state=` | `;device_state=` (see the Package Reference) |
| `;mode=hold` | Use `;hold=true` |
| `volume <0-150>` (master volume) | `master_volume <0-150>`. From v2.6.5, `volume` sets the system volume, `0` to `100`. |
| `{volume}` (master volume) | `{master_volume}`. From v2.6.5, `{volume}` reads the system volume. |

---

*For package layout, menu sections, headers and hooks, see the [Package Reference](https://github.com/ppkantorski/Ultrahand-Overlay/wiki/Package-Reference). Example packages live in [Ultrahand-Packages](https://github.com/ppkantorski/Ultrahand-Packages).*
