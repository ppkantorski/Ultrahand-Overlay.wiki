# Ultrahand Overlay — Command Reference

> **Current as of:** Ultrahand Overlay v2.4.1

This document is the complete reference for writing Ultrahand packages. It covers every command, command header, source function, placeholder variable, and command mode available to package developers.

---

## Table of Contents

1. [Package Structure](#package-structure)
2. [Package Headers](#package-headers)
3. [Command Headers](#command-headers)
4. [Flow Control](#flow-control)
5. [System Commands](#system-commands)
6. [Filesystem Commands](#filesystem-commands)
7. [INI Commands](#ini-commands)
8. [JSON Commands](#json-commands)
9. [Hex Editing Commands](#hex-editing-commands)
10. [Mod Conversion Commands](#mod-conversion-commands)
11. [UI & Display Commands](#ui--display-commands)
12. [Utility Commands](#utility-commands)
13. [Command Modes](#command-modes)
14. [Source Functions](#source-functions)
15. [Placeholder Variables](#placeholder-variables)
16. [Symbol Placeholders](#symbol-placeholders)

---

## Package Structure

Packages live in `/switch/.packages/<YOUR_PACKAGE_NAME>/` and are driven by a `package.ini` file.

Package header fields are written as `;key=value` lines at the very top of `package.ini`, before any section headers. These are not a section — they are file-level directives read when the package is loaded.

```ini
;title='My Package'
;version=1.0.0
;creator=YourName
;about='A short description of what this package does.'
;color=#FFFFFF

[Section Header]

[*Dropdown Command]
;mode=option
list_source '(Option A, Option B, Option C)'

[Execute Something]
copy /path/to/source /path/to/dest
```

### Tab / Page Headers

A package can define two navigable pages (tabs) using empty sections prefixed with `@`. The first `[@Name]` encountered becomes the left page tab; the second becomes the right page tab. Users navigate between them with the left and right D-Pad buttons.

```ini
[@Enhance]

[*Patch Mods]
;mode=forwarder
package_source ./include/patches.ini

[@Integrate]

[*Install Mods]
;mode=forwarder
package_source ./include/install.ini
```

### Special Root-Level Packages

Ultrahand also recognizes two special root-level packages:

| File | Behaviour |
|---|---|
| `/switch/.packages/boot_package.ini` | The `on-boot` entry runs once on system startup. The `boot` entry runs each time the Packages Menu is opened, and again after overlay hiding. |
| `/switch/.packages/exit_package.ini` | The `exit` entry runs each time Ultrahand is fully closed. |

Individual packages can also carry their own `boot_package.ini` and `exit_package.ini` inside their package folder, scoped to that package only.

---

## Package Headers

Package headers are `;key=value` directives placed at the top of `package.ini`, before any `[Section]` headers. Values containing spaces should be wrapped in single quotes.

| Header | Description |
|---|---|
| `;title=<text>` | The display name of the package shown on the Packages Menu. |
| `;display_title=<text>` | An alternative display title used when navigating within the package (overrides `;title=` for the in-package header). |
| `;version=<text>` | The package version string. Exposed via `{package_version}`. |
| `;creator=<text>` | The author name. |
| `;about=<text>` | A short description of the package. |
| `;credits=<text>` | Credits or acknowledgements. |
| `;color=<value>` | Color for the package title. Accepts named colors (`red`, `green`, `blue`, `yellow`, `orange`, `purple`, `pink`, `white`) or a hex value (e.g. `#a264fa`). |
| `;show_widget=<true\|false>` | When `true`, renders the system widget alongside the package header. |
| `;show_version=<true\|false>` | When `true`, forces the menu to display the package version in the subtitle instead of the current section name. `false` by default. |

**Example:**
```ini
;title='Alchemist'
;display_title='Alchemist '
;creator=ppkantorski
;version=1.0.5
;about='This package was designed for managing, converting, and installing mods.'
;credits='Special thanks to contributors.'
;color=#a264fa
;show_widget=true
```

---

## Command Headers

Command headers are placed directly under a `[Section Title]` line and before any commands. They configure how the list item is displayed and executed.

### Display & Behaviour

| Header | Description |
|---|---|
| `;mode=<mode>` | Sets the [command mode](#command-modes). |
| `;footer=<text>` | Pre-defines a default footer label. Used when no footer value yet exists in the package's `config.ini` for this command. |
| `;footer_highlight=<true\|false>` | When `true`, the footer is drawn using the highlight color. |
| `;mini=<true\|false>` | Renders the list item in "mini" mode (reduced height). |
| `;selection_mini=<true\|false>` | Renders dropdown/option selection items in mini mode. |
| `;hold=<true\|false>` | When `true`, the user must hold **A** for ~3 seconds to execute the command. Compatible with `default`, `option`, and `slot` modes. |
| `;progress=<true\|false>` | When `true`, shows the in-progress throbber during toggle execution. |
| `;grouping=<value>` | Controls how `file_source` results are grouped into section headers. See [`;grouping=`](#grouping) under Command Modes. |

### Conditional Visibility

These headers control whether the list item is drawn at all. They can be used individually or combined.

| Header | Description |
|---|---|
| `;system=<value>` | Restricts rendering to a specific system configuration. |
| `;state=<handheld\|docked>` | Only renders the command when the console is in the specified state. |
| `;hos_version=<version>` | Only renders when HorizonOS version satisfies the condition. Supports `>=`, `<=`, `>`, `<` prefixes directly before the version (e.g. `;hos_version=>=18.0.0`). |
| `;ams_version=<version>` | Only renders when Atmosphere version satisfies the condition. Supports the same comparison operators as `;hos_version=`. |

### Table Headers

These headers apply to `[Section Title]` entries that render a table (`mode=table`).

| Header | Description |
|---|---|
| `;alignment=<left\|center\|right>` | Sets text alignment within the table. |
| `;background=<true\|false>` | Draws the table background when `true`. |
| `;header_indent=<true\|false>` | Draws a single header indent on the left side. |
| `;spacing=<integer>` | Sets the row spacing within the table. |
| `;gap=<integer>` | Sets the gap after the table. Alias for `;end_gap=`. |
| `;start_gap=<integer>` | Sets a gap before the table. |
| `;end_gap=<integer>` | Sets the gap after the table. |
| `;offset=<integer>` | Sets a horizontal offset for table content. |
| `;scrollable=<true\|false>` | Enables scrolling on the table. `false` by default — must be explicitly set to scroll. |
| `;top_pivot=<true\|false>` | Makes the top of the table selectable/focusable. |
| `;bottom_pivot=<true\|false>` | Makes the bottom of the table selectable/focusable. |
| `;wrapping_mode=<none\|char\|word>` | Enables text wrapping for section text within the table. |
| `;wrapping_indent=<true\|false>` | Draws an indent on wrapped continuation lines. |
| `;polling=<true\|false>` | When `true`, placeholder values in the table update approximately once per second. `false` by default. |
| `;section_text_color=<color>` | Sets the color for section text. Accepts theme color names or hex values. |
| `;info_text_color=<color>` | Sets the color for info/value text. |

### Trackbar Headers

These headers apply to trackbar modes.

| Header | Description |
|---|---|
| `;min_value=<int>` | Minimum value. |
| `;max_value=<int>` | Maximum value. |
| `;steps=<int>` | Total number of steps (for `step_trackbar`). |
| `;units=<string>` | Units label displayed alongside the value (e.g. `%`, `MHz`). |
| `;unlocked=<true\|false>` | Marks the trackbar as unlocked for immediate interaction. |
| `;on_every_tick=<true\|false>` | Execute commands on every tick rather than only on release. |

---

## Flow Control

### `try:` Block

Wraps subsequent commands so that a command failure does not halt execution. Multiple `try:` blocks can be used in sequence; each runs until success is reached within that block.

```ini
[Try Example]
try:
copy /source/file.txt /dest/file.txt
set-footer Copied!
try:
!path_exists /source/file.txt
set-footer Source missing
```

### `on:` / `off:` Blocks

Used in `;mode=toggle` commands to specify what executes when the toggle is turned on or off.

```ini
[Toggle Example]
;mode=toggle?on
on:
backlight on
off:
backlight off
```

### `erista:` / `mariko:` Blocks

Conditionally executes commands based on the hardware generation of the device.

```ini
[Hardware-Specific]
erista:
copy /source/erista_file.bin /dest/
mariko:
copy /source/mariko_file.bin /dest/
```

---

## System Commands

### `reboot`

Restarts the system. Supports multiple reboot targets.

```
reboot
reboot hekate
reboot UMS
reboot boot <NAME_OF_BOOT_ENTRY>
reboot ini <NAME_OF_INI_ENTRY>
reboot ini <NAME_OF_INI_ENTRY> <DUPLICATE_INDEX>
reboot <PATH_TO_PAYLOAD_BINARY>
```

Boot entries reference entries within `hekate_ipl.ini`. `UMS` must be uppercase. `hekate` is case-insensitive.

When Atmosphere files (e.g. `stratosphere.romfs`) have been staged with a `.ultra` extension by the Atmosphere updater workflow, any `reboot` command automatically triggers the Ultrahand Updater payload to complete the installation before rebooting.

### `shutdown`

Shuts down the system or all connected Bluetooth controllers.

```
shutdown
shutdown controllers
```

### `backlight`

Controls the screen backlight in handheld mode.

```
backlight on
backlight off
backlight <PERCENTAGE>
backlight auto on
backlight auto off
```

`<PERCENTAGE>` is an integer (e.g. `backlight 75` sets brightness to 75%). `backlight auto on/off` controls the system's auto-brightness feature.

### `volume`

Sets the system master volume level. Accepts values from `0` to `150`. Values above `100` make use of the Master Volume patch for unbounded volume scaling.

```
volume <PERCENTAGE>
```

**Example — Volume Slider:**
```ini
[Volume Level]
;mode=trackbar
;min_value=0
;max_value=150
;units=%
;on_every_tick=true
volume {value}
```

### `set-region`

Sets the system region. Requires a reboot to apply. The region argument is case-insensitive.

```
set-region <REGION>
```

`<REGION>` is one of: `JPN`, `USA`, `EUR`, `AUS`, `HTK`, `CHN`.

---

## Filesystem Commands

### `mkdir` / `make`

Creates a directory, including all intermediate directories.

```
mkdir <directory_path>
```

### `copy` / `cp`

Copies a file or directory. Supports wildcard patterns (`*`).

```
copy <source_path> <destination_path>
copy <source_path> <destination_path> -filter <PATH_TO_FILTER_TXT>
```

`-filter` accepts a path to a text file containing a newline-separated list of files/folders to exclude from wildcard resolution. Relative paths (`./`, `../`) are supported within filter files.

### `move` / `mv`

Moves or renames a file or directory. Supports wildcard patterns.

```
move <source_path> <destination_path>
move <source_path> <destination_path> -filter <PATH_TO_FILTER_TXT>
```

### `rename`

Alias for `move`. Behaves identically.

```
rename <source_path> <destination_path>
```

### `delete` / `del`

Deletes a file or directory. Supports wildcard patterns.

```
delete <file_or_directory_path>
delete <file_or_directory_path> -filter <PATH_TO_FILTER_TXT>
```

### `copy`, `move`, `delete` — Wildcard Safety

Patterns with multiple consecutive wildcards (e.g. `**`) or patterns that resolve to `null*` / `*null` are treated as dangerous and return a failed command without executing.

### `mirror_copy` / `mirror_cp`

Mirrors the contents of a source directory into a destination, copying only the files that exist in the source. The destination path is optional and defaults to `sdmc:/`.

```
mirror_copy <source_path>
mirror_copy <source_path> <destination_path>
```

### `mirror_delete` / `mirror_del`

Deletes files from the destination that exist in the source directory. The destination path is optional and defaults to `sdmc:/`.

```
mirror_delete <source_path>
mirror_delete <source_path> <destination_path>
```

### `download`

Downloads a file from a URL to a local destination. Performs a one-time NTP sync to `pool.ntp.org` on the first call after startup to prevent SSL handshake failures caused by time de-synchronization.

```
download <file_url> <destination_path>
```

### `download-no-retry`

Same as `download` but makes zero retry attempts on failure.

```
download-no-retry <file_url> <destination_path>
```

### `unzip`

Extracts a ZIP archive to the specified destination.

```
unzip <zip_file_path> <destination_path>
```

### `touch`

Creates an empty file at the specified path if it does not already exist.

```
touch <file_path>
```

### `compare`

Compares two file lists (or wildcard-resolved path lists) and writes the results — files present in both lists — to an output file.

```
compare <path_1> <path_2> <output_path>
```

If `<path_1>` contains a wildcard (`*`), wildcard resolution is used for both lists. All three arguments are required.

### `flag`

Creates empty text files named after each file/folder matched by the source pattern, placed in the output directory.

```
flag <input_path_wildcard_pattern> <output_dir>
```

### `dot-clean`

Removes all macOS metadata files (files beginning with `._`) and all `.DS_Store` files from a directory and all of its subdirectories.

```
dot-clean <directory_path>
```

### `path_exists`

Returns command success if the specified path exists, failure otherwise. Intended for use inside `try:` blocks.

```
path_exists <path>
```

### `!path_exists`

The inverse of `path_exists` — returns command success if the path does **not** exist.

```
!path_exists <path>
```

---

## INI Commands

### `set-ini-val` / `set-ini-value`

Creates or updates a key-value pair within a section of an INI file. Creates the file and/or section if they do not exist.

```
set-ini-val <file_path> <section> <key> <value>
```

### `set-ini-key`

Renames a key within a section of an INI file.

```
set-ini-key <file_path> <section> <current_key> <new_key>
```

### `add-ini-section`

Adds a new section to an INI file. Creates the file if it does not exist.

```
add-ini-section <file_path> <section>
```

### `rename-ini-section`

Renames an existing section in an INI file.

```
rename-ini-section <file_path> <current_section> <new_section>
```

### `remove-ini-section`

Removes an entire section from an INI file.

```
remove-ini-section <file_path> <section>
```

### `remove-ini-key`

Removes a key-value pair from a section of an INI file.

```
remove-ini-key <file_path> <section> <key>
```

### `set-ini-val-matching-key`

In every section of an INI file that contains `<pattern_key>`, sets `<desired_key>` to `<desired_value>`. The `<pattern_key>` slot searches across all sections; an empty string matches all sections.

```
set-ini-val-matching-key <file_path> <pattern_key> <desired_key> <desired_value>
```

### `remove-ini-key-matching-key`

In every section of an INI file that contains `<pattern_key>`, removes `<desired_key>`.

```
remove-ini-key-matching-key <file_path> <pattern_key> <desired_key>
```

---

## JSON Commands

### `set-json-val` / `set-json-value`

Sets a value in a JSON file by key. Creates the file and/or key if they do not exist.

```
set-json-val <json_path> <key> <value>
```

### `set-json-key`

Renames a key in a JSON file.

```
set-json-key <json_path> <current_key> <new_key>
```

---

## Hex Editing Commands

### `hex-by-offset`

Writes hex data at an absolute byte offset within a file.

```
hex-by-offset <file_path> <offset> <hex_data>
```

### `hex-by-custom-offset`

Writes hex data at an offset relative to a custom search pattern within a file. The offset can be a decimal integer or a hex value prefixed with `#`.

```
hex-by-custom-offset <file_path> <custom_pattern> <offset> <hex_data>
```

### `hex-by-custom-decimal-offset`

Writes a decimal value (auto-converted to hex) at an offset relative to a custom pattern.

```
hex-by-custom-decimal-offset <file_path> <custom_pattern> <offset> <decimal_data> [byte_group_size]
```

`byte_group_size` defaults to 2 (1 byte) and auto-scales with value magnitude. Set it explicitly when the decimal value is `0`.

### `hex-by-custom-rdecimal-offset`

Same as `hex-by-custom-decimal-offset` but writes the value in reverse byte order (little-endian).

```
hex-by-custom-rdecimal-offset <file_path> <custom_pattern> <offset> <rdecimal_data> [byte_group_size]
```

### `hex-by-swap`

Replaces one hex pattern with another. Optionally targets a specific occurrence.

```
hex-by-swap <file_path> <hex_to_replace> <hex_replacement> [occurrence]
```

If `[occurrence]` is omitted, all instances are replaced.

### `hex-by-string`

Replaces a string pattern with another string. Both are auto-converted to hex before editing.

```
hex-by-string <file_path> <string_to_replace> <string_replacement> [occurrence]
```

### `hex-by-decimal`

Replaces a decimal value with another decimal value. Values are converted to hex before editing.

```
hex-by-decimal <file_path> <decimal_to_replace> <decimal_replacement> [byte_group_size] [occurrence]
```

> **Note:** When specifying `[occurrence]`, `byte_group_size` must also be provided.

### `hex-by-rdecimal`

Same as `hex-by-decimal` but operates in reverse byte order (little-endian).

```
hex-by-rdecimal <file_path> <decimal_to_replace> <decimal_replacement> [byte_group_size] [occurrence]
```

### `hex-by-pattern`

Replaces all data matching a hex wildcard pattern with replacement hex data.

```
hex-by-pattern <file_path> <hex_pattern_to_replace> <hex_data_replacement>
```

---

## Mod Conversion Commands

### `pchtxt2ips`

Converts a `.pchtxt` mod file into an `.ips` patch file. Also creates an empty title ID text file alongside the IPS mod for mod manager compatibility.

```
pchtxt2ips <pchtxt_file_path> <output_directory>
```

### `pchtxt2cheat`

Converts and installs a `.pchtxt` mod as an Atmosphere cheat.

```
pchtxt2cheat <source_path> [cheat_name]
```

`[cheat_name]` is optional. If omitted, the cheat name is derived from the source file.

---

## UI & Display Commands

### `notify` / `notification`

Queues a notification prompt that appears as an on-screen overlay.

```
notify <MESSAGE> [FONT_SIZE] [TEXT_ALIGNMENT] [SPLIT_TYPE] [DURATION_MS] [TITLE] [SHOW_TIME] [APP_NAME]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `MESSAGE` | string | _(required)_ | Notification text. Up to 4 lines can be displayed. |
| `FONT_SIZE` | integer (1–34) | 24 (with title), 26 (without) | Font size for the message text. |
| `TEXT_ALIGNMENT` | `left`, `center`, `right` | `center` (no title), `left` (with title) | Text alignment. |
| `SPLIT_TYPE` | `word`, `char` | `word` | How the text wraps across lines. |
| `DURATION_MS` | integer (≥500) | `4000` | Display duration in milliseconds. A value of `0` keeps it visible until dismissed. |
| `TITLE` | string | _(none)_ | Optional notification title. |
| `SHOW_TIME` | `true`, `false` | `true` | Shows a timestamp alongside the title. Requires a title to have any effect. |
| `APP_NAME` | string | _(none)_ | Associates the notification with an icon. Looks for `/config/ultrahand/assets/notifications/{APP_NAME}.rgba`. To use `APP_NAME` without a title, pass `""` for the title. |

All `[]` parameters are optional and interpreted based on their value and position.

### `notify-now` / `notification-now`

Same as `notify` but always displays immediately in slot 0 at highest priority, bypassing the queue. The default duration for `notify-now` is 3000 ms.

```
notify-now <MESSAGE> [FONT_SIZE] [TEXT_ALIGNMENT] [SPLIT_TYPE] [DURATION_MS] [TITLE] [SHOW_TIME] [APP_NAME]
```

### API (External) Notifications

External programs (including sys-modules) can trigger notifications by writing a JSON file to:

```
/config/ultrahand/notifications/{APP_ID}-{UNIQUE_ID}.notify
```

**JSON Format:**
```json
{
    "text": "This is a notification.",
    "font_size": 24,
    "split_type": "word",
    "alignment": "left",
    "duration": 4000,
    "title": "My App",
    "show_time": "true",
    "priority": 20
}
```

All fields except `"text"` are optional. Notifications can be filtered per app by creating `/config/ultrahand/flags/notifications/{APP_ID}.flag`.

Notification icons must be 50×50 px RGBA format and go at: `/config/ultrahand/assets/notifications/{APP_ID}.rgba`

### `set-footer`

Sets the footer label for the current command item, writing the value to the package's `config.ini`. If the value contains the word `null`, the command is marked as failed and no change is made.

```
set-footer <text>
```

### `refresh`

Triggers a reload of the current package page, the active theme, the current package data, or the wallpaper.

```
refresh
refresh theme
refresh package
refresh wallpaper
```

When called without arguments, the page is refreshed and the cursor returns to the top. Use `refresh-to` to return the cursor to a specific item.

### `refresh-to`

Refreshes the current page and moves the cursor to the item matching the specified name and optional value.

```
refresh-to <ITEM_NAME> [ITEM_VALUE] [EXACT_MATCH]
```

`EXACT_MATCH` is `true` by default. When `false`, checks if the value/version string is contained within the item text rather than requiring an exact match.

### `back`

Simulates a **B** button press, navigating back one level in the menu.

```
back
```

### `open`

Opens an overlay from a package command, optionally passing launch arguments.

```
open <PATH_TO_OVERLAY_FILE> [LAUNCH_ARG_1] [LAUNCH_ARG_2] ...
```

### `exec`

Executes a named entry from a package INI file on the interpreter thread.

```
exec <ENTRY_NAME>
exec <ENTRY_NAME> <PATH_TO_INI_FILE>
```

When `PATH_TO_INI_FILE` is omitted, commands are pulled from `boot_package.ini` in the current package's folder. When provided, the path must end in `.ini`.

### `exit`

Closes Ultrahand. Optionally navigates to the Overlays or Packages menu on exit.

```
exit
exit overlays
exit packages
```

### `logging`

Enables command and error logging for the current package execution. Logs are written to `log.txt` in the package folder. Root package logging writes to `sdmc:/switch/.packages/log.txt`.

```
logging
```

### `clear`

Clears Ultrahand-internal caches or log files.

```
clear log
clear hex_sum_cache
```

`clear log` deletes the current package's `log.txt`. `clear hex_sum_cache` clears the in-memory hex offset cache.

---

## Utility Commands

There are no commands in a standalone "Utility" category. Commands previously described here have been moved to their correct sections above (`compare` is under [Filesystem Commands](#filesystem-commands)).

---

## Command Modes

The `;mode=` header defines how a list item behaves and is rendered.

### `;mode=default`

Standard execution. The command runs immediately when the user presses **A**.

```ini
[Reboot]
;mode=default
reboot
```

### `;mode=toggle`

A toggle that switches between `on` and `off` states. Use `toggle?on` or `toggle?off` to set the initial default state for when the toggle has never been clicked.

```ini
[Auto Brightness]
;mode=toggle?on
on:
backlight auto on
off:
backlight auto off
```

> **Note:** `;mode=hold` is no longer a valid command mode. Use `;hold=true` with `default`, `option`, or `slot` instead.

### `;mode=option`

Displays a dropdown list of options. The selected option is shown as the footer.

```ini
[*Graphics Quality]
;mode=option
list_source '(Low, Medium, High, Ultra)'
```

### `;mode=slot`

Similar to `option`, but uses a distinct display symbol. Footer labels are preserved from `config.ini`. Use `set-footer {list_source(*)}` to write the active selection to the footer.

```ini
[*Save Slot]
;mode=slot
list_source '(Slot A, Slot B, Slot C)'
set-footer {list_source(*)}
```

### `;mode=trackbar`

A continuous slider between a minimum and maximum value.

```ini
[Brightness]
;mode=trackbar
;min_value=0
;max_value=100
;units=%
backlight {value}
```

### `;mode=step_trackbar`

A slider with a fixed number of discrete steps.

```ini
[CPU Profile]
;mode=step_trackbar
;min_value=0
;max_value=5
;steps=6
```

### `;mode=named_step_trackbar`

A step trackbar where each step has a named label drawn from a `list_source` or `list_file_source`. Does not use `;min_value=`, `;max_value=`, `;units=`, or `;steps=`.

```ini
[Performance Mode]
;mode=named_step_trackbar
list_source '(Eco, Normal, Boost, Turbo)'
```

### `;mode=table`

Renders a structured display table. Tables support live placeholder polling when `;polling=true`.

```ini
[System Info]
;mode=table
;alignment=left
;polling=true
'Atmosphere'='{ams_version}'
'HorizonOS'='{hos_version}'
```

### `;mode=forwarder`

Points to another package's `.ini` file, opening it as a sub-menu.

```ini
[*Advanced Options]
;mode=forwarder
package_source './include/advanced.ini'
```

### `;grouping=`

Controls how `file_source` results are grouped into section headers within the list. Only valid on commands that use `file_source`.

| Value | Behaviour |
|---|---|
| `default` | No grouping. Items are listed without section headers. |
| `split` | Groups by the parent folder name of each matched file. |
| `split2` | Groups by the portion of the parent folder name **before** the first ` - ` separator; the portion after becomes the item label. |
| `split3` | Groups by the portion of the **filename** before the first ` - ` separator; the portion after becomes the item label. |
| `split4` | Groups by the grandparent folder name (two levels up). |
| `split5` | Same split logic as `split2` but for `file_source` types where `split2` is not applicable. |

```ini
[*Patch List]
;mode=option
;grouping=split2
file_source './pchtxts/*/*.pchtxt'
```

---

## Source Functions

Source functions define where list data is pulled from and act as dynamic input providers for commands and placeholders.

### `list_source`

Defines an inline list of values for `option`, `slot`, `named_step_trackbar`, or other list-based modes.

```ini
list_source '(Value A, Value B, Value C)'
```

Use `{list_source(<INDEX>)}` in commands to reference a specific item by zero-based index. Use `{list_source(*)}` to reference the currently selected item (for use with `set-footer`).

### `list_file_source`

Reads entries from a plain text file (one entry per line).

```
list_file_source <PATH_TO_TEXT_FILE>
```

Also compatible with tables, where it renders each line as a row.

### `list`

Inline source directive for defining a list from a literal string, usable within a command context.

```
list '(Item 1, Item 2, Item 3)'
```

### `list_file`

Inline source directive for reading a list from a text file within a command context.

```
list_file <PATH_TO_TEXT_FILE>
```

### `file_source`

Iterates over files matching a wildcard pattern, exposing each matched file as a source value. In `on:` / `off:` toggle sections, evaluates file existence to determine toggle state.

```
file_source <wildcard_path_pattern>
```

Additional variables available within `file_source` contexts:

| Variable | Description |
|---|---|
| `{file_name}` | The filename (without extension) of the current matched file. |
| `{folder_name}` | The name of the parent folder of the current matched file. |
| `{sourced_path}` | The full resolved path of the current matched file. |

### `filter`

Inline source directive that excludes specific paths from the results of the enclosing `file_source` resolution.

```
filter <PATH_TO_FILTER_TXT>
```

### `ini_file_source`

Uses section names from an INI file as the list values.

```
ini_file_source <PATH_TO_INI_FILE>
```

### `json_source`

Inline source directive for defining a JSON object from a literal string within a command context.

```
json_source '[{"key":"value"}, ...]' <key>
```

Use `{json_source(<KEY>)}` to retrieve values from the loaded JSON.

### `json_file_source`

Reads a JSON file as the data source. Optionally filters by a specific key.

```
json_file_source <PATH_TO_JSON_FILE> [json_key]
```

Additional variables available within `json_file_source` contexts:

| Variable | Description |
|---|---|
| `{jsonPath}` | The file path to the JSON data source. |
| `{jsonKey}` | The optional key used for filtering. |

### `json`

Inline source directive for defining a JSON mapping from a literal string within a command context.

```
json '{"key1":"value1","key2":"value2"}'
```

Use `{json(<KEY>)}` to retrieve values from the loaded JSON.

### `json_file`

Inline source directive for reading JSON data from a file within a command context.

```
json_file <PATH_TO_JSON_FILE>
```

### `hex_file`

Inline source directive for reading and parsing hex data from a binary file.

```
hex_file <PATH_TO_FILE>
```

### `ini_file`

Reads a value from an INI file, making it available via placeholder.

```
ini_file <PATH_TO_INI_FILE>
```

Used as `{ini_file(<SECTION>, <KEY>)}` in commands.

### `package_source`

Forwards execution to another package's INI file. Used with `;mode=forwarder`.

```
package_source '<PATH_TO_PACKAGE_INI_FILE>'
```

---

## Placeholder Variables

Placeholders are resolved at runtime and inserted into command arguments. They use `{...}` syntax.

### Device Information

| Placeholder | Description |
|---|---|
| `{ram_vendor}` | RAM vendor name (e.g. `Samsung`). |
| `{ram_model}` | RAM model number. |
| `{ams_version}` | Atmosphere version (e.g. `1.7.1`). |
| `{hos_version}` | Horizon OS version (e.g. `18.1.0`). |
| `{cpu_speedo}` | CPU speedo fuse value. |
| `{cpu_iddq}` | CPU IDDQ fuse value. |
| `{gpu_speedo}` | GPU speedo fuse value. |
| `{gpu_iddq}` | GPU IDDQ fuse value. |
| `{soc_speedo}` | SOC speedo fuse value. |
| `{soc_iddq}` | SOC IDDQ fuse value. |
| `{title_id}` | Title ID of the currently running game/application. Returns `null` when no title is active. |
| `{build_id}` | Build ID of the currently running game/application. |
| `{local_ip}` | Local IP address of the device. |
| `{backlight}` | Current handheld backlight level. |
| `{volume}` | Current system master volume level. |
| `{package_version}` | Version string of the current package (from the package header). |

### Trackbar / List State

| Placeholder | Description |
|---|---|
| `{value}` | Current value of the active trackbar/slider. |
| `{index}` | Current index of the active selection or list. |

### Source Accessors

| Placeholder | Description |
|---|---|
| `{list_source(<INDEX>)}` | Fetches an item from the current `list_source` by zero-based index. |
| `{list_source(*)}` | Returns the currently selected item from the active `list_source`. |
| `{json(<KEY>)}` | Fetches a value from the current inline JSON source by key. |
| `{json_source(<KEY>)}` | Fetches a value from the current `json_source` by key. |
| `{ini_file(<SECTION>, <KEY>)}` | Returns the value for a key in a section of the current INI source. |

### String Manipulation

| Placeholder | Description |
|---|---|
| `{slice(<STRING>, <START>, <END>)}` | Returns a substring from `START` to `END` (exclusive). |
| `{split(<STRING>, <PATTERN>, <INDEX>)}` | Splits a string by a delimiter and returns the part at `INDEX`. |
| `{length(<STRING>)}` | Returns the character count of the string. Leading and trailing whitespace is trimmed. |

### Numeric & Encoding Conversions

| Placeholder | Description |
|---|---|
| `{decimal_to_hex(<DECIMAL>)}` | Converts a decimal integer to a hex string. |
| `{decimal_to_hex(<DECIMAL>, <BYTE_GROUP_SIZE>)}` | Same, with explicit byte group size (`2`=`XX`, `4`=`XXXX`, etc.). |
| `{ascii_to_hex(<ASCII>)}` | Converts an ASCII string to its hex representation. |
| `{hex_to_rhex(<HEX>)}` | Reverses byte order of a hex string (e.g. big-endian → little-endian). |
| `{hex_to_decimal(<HEX>)}` | Converts a hex string to its decimal representation. |
| `{base64_decode(<ENCODED_STRING>)}` | Decodes a Base64-encoded string. |

### Math & Logic

| Placeholder | Description |
|---|---|
| `{math(<EXPRESSION>)}` | Evaluates a mathematical expression. Supports `+`, `-`, `*`, `/`, `%`, and parentheses. |
| `{math(<EXPRESSION>, true)}` | Same, but forces integer output. |
| `{random(<START>, <END>)}` | Returns a random integer between `START` and `END` (inclusive). |

### Time

| Placeholder | Description |
|---|---|
| `{timestamp}` | Returns the current Unix timestamp as a string. |
| `{timestamp(<FORMAT>)}` | Returns the current time formatted per a `strftime` format string (e.g. `{timestamp(%Y-%m-%d)}`, `{timestamp(%s.%f)}` for fractional seconds). |

---

## Symbol Placeholders

These render as graphical button/UI symbols rather than text.

### Controller Buttons

| Placeholder | Symbol |
|---|---|
| `{A}`, `{B}`, `{X}`, `{Y}` | Face buttons |
| `{L}`, `{R}`, `{ZL}`, `{ZR}` | Shoulder / trigger buttons |
| `{DUP}`, `{DDOWN}`, `{DLEFT}`, `{DRIGHT}` | D-Pad directions |
| `{LS}`, `{RS}` | Left stick / right stick clicks |
| `{PLUS}`, `{MINUS}` | Plus and Minus buttons |

### System Buttons

| Placeholder | Symbol |
|---|---|
| `{POWER}` | Power button |
| `{HOME}` | Home button |
| `{CAPTURE}` | Capture button |

### Directional Arrows

| Placeholder | Symbol |
|---|---|
| `{UP_ARROW}`, `{DOWN_ARROW}`, `{LEFT_ARROW}`, `{RIGHT_ARROW}` | Cardinal arrows |
| `{RIGHT_UP_ARROW}`, `{RIGHT_DOWN_ARROW}`, `{LEFT_UP_ARROW}`, `{LEFT_DOWN_ARROW}` | Diagonal arrows |

### UI Icons

| Placeholder | Symbol |
|---|---|
| `{REFRESH_SYMBOL}` | Refresh/reload icon |
| `{WARNING_SYMBOL}` | Warning/caution icon |
| `{INFO_SYMBOL}` | Information icon |

---

## Complete Example Package

```ini
;title='Example Package'
;version=1.2.0
;creator=YourName
;about='Demonstrates common Ultrahand package patterns.'

[@Main]

; === Boot commands (run when the Packages Menu is opened) ===
[boot]
try:
path_exists /config/mypackage/initialized.flag
refresh

[on-boot]
touch /config/mypackage/initialized.flag

; === System Info Table ===
[System Info]
;mode=table
;alignment=left
;polling=true
'Atmosphere'='{ams_version}'
'HorizonOS'='{hos_version}'
'IP Address'='{local_ip}'

[@Controls]

; === Volume Control ===
[Volume]
;mode=trackbar
;min_value=0
;max_value=150
;units=%
;on_every_tick=true
volume {value}

; === Brightness ===
[Auto Brightness]
;mode=toggle?off
on:
backlight auto on
off:
backlight auto off

; === Reboot Options ===
[*Reboot To]
;mode=option
list_source '(System, Hekate, UMS)'
try:
reboot {list_source(0)}
notify Rebooting...

; === Performance Mode (Named Steps) ===
[Performance Mode]
;mode=named_step_trackbar
list_source '(Eco, Normal, Boost, Turbo)'

; === Download and Install ===
[Install Update]
;hold=true
try:
download https://example.com/mod.zip /config/mypackage/downloads/
unzip /config/mypackage/downloads/mod.zip sdmc:/
delete /config/mypackage/downloads/mod.zip
notify-now "Update installed! Reboot to apply."
try:
!path_exists /config/mypackage/downloads/mod.zip
set-footer Installed ✓
```

---

*For the latest updates, examples, and community packages, visit [github.com/ppkantorski/Ultrahand-Overlay](https://github.com/ppkantorski/Ultrahand-Overlay).*