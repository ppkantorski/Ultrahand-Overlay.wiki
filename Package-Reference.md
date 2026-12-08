> **Current as of:** Ultrahand Overlay v2.6.5

This page explains how an Ultrahand package is put together: the folder, the package file, how sections become menu items, the headers that control each item, hooks, and the files Ultrahand writes for you. For the commands themselves, see the [Command Reference](https://github.com/ppkantorski/Ultrahand-Overlay/wiki/Command-Reference).

---

## Contents

1. [Package Folder](#package-folder)
2. [File Format](#file-format)
3. [Package Headers](#package-headers)
4. [How Sections Become Menu Items](#how-sections-become-menu-items)
5. [Item Modes](#item-modes)
6. [Selection Lists](#selection-lists)
7. [Command Headers](#command-headers)
8. [Footers and Saved State](#footers-and-saved-state)
9. [Hooks](#hooks)
10. [The Root Package](#the-root-package)
11. [Translations](#translations)
12. [Memory and Buffer Settings](#memory-and-buffer-settings)
13. [Complete Example](#complete-example)

---

## Package Folder

Each package is a folder in `/switch/.packages/` with a `package.ini` inside.

```
/switch/.packages/
└── MyPackage/
    ├── package.ini          required: headers and menu
    ├── config.ini           written by Ultrahand: footers, toggle states, trackbar values
    ├── boot_package.ini     optional: runs when the package opens, and holds sections for exec
    ├── exit_package.ini     optional: runs when the package closes
    ├── log.txt              written when logging is on (see the logging command)
    └── lang/
        ├── en.json          optional translations
        └── ja.json
```

Inside a script, `./` means the package folder, so `./config.ini` is `/switch/.packages/MyPackage/config.ini`.

---

## File Format

`package.ini` looks like an INI file, but each section is a menu entry and each line under it is an UltraScript command or a header.

- `[Section Name]` must be on its own line, starting in the first column, with nothing after the `]`.
- Lines starting with `#` in the first column are comments.
- Lines starting with `;` are headers. Unknown ones are ignored, so `;` can be used for comments inside a section.
- Lines can be up to 1023 characters.
- Use single or double quotes around values that contain spaces. See [Line rules](https://github.com/ppkantorski/Ultrahand-Overlay/wiki/Command-Reference#line-rules) for the details.

A minimal package:

```ini
;title=My Package
;version=1.0.0
;creator=YourName
;about=Toggles a couple of things.

[Reboot to hekate]
reboot hekate

[Shutdown]
shutdown
```

---

## Package Headers

Package headers describe the package itself. Put them at the top of `package.ini`. Each value runs to the end of the line or to the next `;`, and surrounding quotes are optional.

| Header | Meaning |
|---|---|
| `;title=` | Name shown in the Packages list and at the top of the package. Defaults to the folder name. Users can translate it with `/switch/.packages/lang/` (see [Translations](#translations)). |
| `;display_title=` | Different name to show inside the package, if you want one. |
| `;version=` | Version string. Also available as `{package_version}`. |
| `;creator=` | Author. Several names can be separated with commas. |
| `;about=` | Short description, shown in Package Info. |
| `;credits=` | Credits, shown in Package Info. |
| `;color=` | Title color inside the package: `green`, `red`, `blue`, `yellow`, `orange`, `pink`, `purple`, `white`, or `#RRGGBB` (the `#` is required). |
| `;show_version=true` | Show the version under the title instead of the current section name. Default `false`. |
| `;show_widget=true` | Show the clock and status widget inside the package. |

Users can turn off custom title colors with `In-Package Titles` under `Label Colors` in `Settings > Theme` (the second page, D-pad right), in which case every package uses the theme's color.

---

## How Sections Become Menu Items

Ultrahand reads the sections in order and decides what each one is by its name and whether it has any lines under it.

| Section | Has commands? | Becomes |
|---|---|---|
| `[Name]` | No | A category header. |
| `[Package Info]` | No | A table with title, version, creator, about and credits. |
| `[@Name]` | No | A page tab. The first one is the left page, the second the right page. Switch with left/right on the D-pad. |
| `[Name]` | Yes | A regular item. Pressing **A** runs it (or opens it, for toggles, trackbars and so on). |
| `[Name - Text]` | Yes | A regular item named `Name` with `Text` as a fixed footer. |
| `[*Name]` | No | A submenu. Opening it shows the sections that follow, up to the next empty section. |
| `[*Name]` | Yes, with a `*_source` line | A selection list (see [Selection Lists](#selection-lists)). |
| `[*Name]` | Yes, with `;mode=forwarder` | A forwarder to another package file (see [Forwarders](#forwarders)). |

A submenu section may contain `;mini=true` or `;mode=slot` and still count as empty.

Pressing **-** (minus) on any item shows its script without running it.

```ini
[@Tools]

[Info]
[Package Info]

[System]
[Reboot]
reboot

[*Advanced]
[Clear Logs]
clear log
[Reset Hex Cache]
clear hex_sum_cache

[Back to Main List]
[Shutdown]
shutdown

[@Mods]
...
```

Here `Advanced` opens a submenu holding `Clear Logs` and `Reset Hex Cache`. The empty `[Back to Main List]` ends the submenu and starts a new category on the main page.

---

## Item Modes

Set with `;mode=` on the line under the section name.

### `default`

Runs the script when **A** is pressed. You don't need to write `;mode=default`.

### `toggle`

An ON/OFF switch. Lines after `on:` run when it's switched on, lines after `off:` when it's switched off, and lines before either run in both cases. The new state is saved when the script succeeds; if it fails, the toggle flips back.

```ini
[DNS MITM]
;mode=toggle
;toggle_state_condition=matching_ini_val /atmosphere/config/system_settings.ini atmosphere enable_dns_mitm u8!0x1
on:
set-ini-val /atmosphere/config/system_settings.ini atmosphere enable_dns_mitm u8!0x1
off:
set-ini-val /atmosphere/config/system_settings.ini atmosphere enable_dns_mitm u8!0x0
```

Which state a toggle starts in is decided in this order:

1. `;toggle_state_condition=`, if present.
2. If the `on:` part has a `file_source <PATH>`, whether that path exists.
3. The state saved in `config.ini` from last time.
4. The default in the mode, `;mode=toggle?on` or `;mode=toggle?off`.

`toggle_state_condition` is the most reliable choice, because it reads the real state of the system every time the menu is built. With the `matching_val` check it can also compare a placeholder:

```ini
[Airplane Mode]
;mode=toggle
;toggle_state_condition=matching_val {airplane_state} on
on:
airplane on
off:
airplane off
```

### `option`

Used on a `[*Name]` selection list. The list behaves like a set of radio buttons: the current choice is marked, and the item shows the option symbol as its footer until `set-footer` gives it something else. See [Selection Lists](#selection-lists).

### `slot`

Like `option`. On a `[*Name]` submenu, it makes the submenu show the option symbol instead of the dropdown arrow.

### `trackbar`, `step_trackbar`, `named_step_trackbar`

Sliders. The script runs when the value changes, with `{value}` set to the new value.

```ini
[Volume]
;mode=trackbar
;min_value=0
;max_value=150
;units=%
;on_every_tick=true
volume {value}

[Fan Curve]
;mode=step_trackbar
;min_value=20
;max_value=100
;steps=5
set-ini-val ./config/fan.ini fan target {value}

[Profile]
;mode=named_step_trackbar
list_source '(Quiet, Balanced, Performance)'
set-ini-val ./config/profile.ini profile mode {value}
set-ini-val ./config/profile.ini profile index {index}
```

- `trackbar` moves through every whole number from min to max.
- `step_trackbar` moves in `;steps=` evenly spaced steps.
- `named_step_trackbar` takes its steps from a `list_source` or `list_file_source`. `{value}` is the step label and `{index}` its position from 0. It ignores `;min_value=`, `;max_value=`, `;steps=` and `;units=`.
- The last value and index are saved in `config.ini` and restored next time, unless `;value=` sets where the bar starts.
- If the script fails, it's retried a few times.
- With `;on_every_tick=true` the script also runs while the D-pad is held. Without it, it runs on each press and when a hold or touch slide ends.

#### Starting at a live value

`;value=` sets the value the bar starts at. It's read each time the menu opens, so the bar follows changes made outside the package, such as the volume buttons or Quick Settings. It takes placeholders and chains them like a command line (`{backlight}`, `{volume}`, `{ini_file(...)}`, `{json_file(...)}`, `{math(...)}`, `{if_...}` and so on), using the `ini_file`, `json_file` and `hex_file` lines above it in the section. For a `named_step_trackbar` it can be a step's name or its number. If it's missing or doesn't resolve, the bar starts at its last saved value.

```ini
[Brightness]
;mode=trackbar
;units=%
;value={backlight}
backlight {value}
```

#### Icons and layout

- `;icon=` puts an icon on the left of the bar. It takes a glyph or a [symbol placeholder](https://github.com/ppkantorski/Ultrahand-Overlay/wiki/Command-Reference#symbols), such as `{VOLUME}` or `{BRIGHTNESS}`. With `{VOLUME}`, the icon shows as muted at the lowest value.
- `;show_label=false` hides the label and the value. The bar sits in the middle of its row, with the icon still on the left.

```ini
[Volume]
;mode=step_trackbar
;steps=16
;units=%
;icon={VOLUME}
;show_label=false
;value={volume}
volume {value}
```

> **Note:** `;value=`, `;icon=` and `;show_label=` are new in v2.6.5. Earlier versions ignore them.

### `table`

Draws a table instead of an item. Each line is a row: a label and a value.

```ini
[System]
;mode=table
;polling=true
'Atmosphère' = '{ams_version}'
'Firmware' = '{hos_version}'
'Game' = '{title_id}'
```

- A row's first argument is the left column and the second is the right column. Quote them if they contain spaces.
- Data directives (`ini_file`, `json_file`, `list`, `hex_file` and so on) work as in scripts, so rows can show values from files.
- `list_file_source <FILE>` adds one row per line of the file.
- `erista:` and `mariko:` work, so rows can differ by hardware.
- Lines starting with `;` are skipped, which comments out a row.
- If a placeholder at the start of a row resolves to nothing, the row shifts so the next value becomes the label.
- Labels and values pass through the package's translations.
- `;polling=true` refreshes placeholder values about once a second.

See [Table headers](#table-headers) for layout options.

### `forwarder`

See [Forwarders](#forwarders).

> **Note:** `;mode=text` and `;mode=hold` are accepted but no longer draw anything. Use a table for text, and `;hold=true` for hold-to-run.

---

## Selection Lists

A `[*Name]` section with a source line opens a list of entries. The user picks one, and the script runs with placeholders pointing at that entry.

### Sources

| Source | Entries |
|---|---|
| `file_source <PATTERN>` | Files or folders matching a wildcard pattern |
| `list_source '(a, b, c)'` | Items of an inline list |
| `list_file_source <FILE>` | Lines of a text file |
| `ini_file_source <FILE_OR_PATTERN>` | Section names of an INI file. A wildcard pattern reads several files. Several of these lines add up. |
| `json_source '<JSON>' <KEY>` | The `<KEY>` field of each object in a JSON array |
| `json_file_source <FILE> <KEY>` | The same, from a file |

For the other sources, only the first one in a section is used. Sources can be built from placeholders, including data directives set on earlier lines, for example `file_source './{ini_file(paths,mods)}/*'`.

Entries whose name starts with `.` are hidden. Lists show up to 400 entries, or all of them with 8 MB or more of overlay memory.

```ini
[*Install Theme]
;mode=option
file_source /themes/*.ini
copy {file_source} /config/ultrahand/theme.ini
set-footer {file_name}
refresh theme
```

See [Selection placeholders](https://github.com/ppkantorski/Ultrahand-Overlay/wiki/Command-Reference#selection-placeholders) for `{file_source}`, `{file_name}`, `{list_source(*)}` and the rest.

### Filters

`filter <ENTRY_OR_PATTERN>` removes entries from the list. It can be a single path or name, or a wildcard pattern. Use as many filter lines as you need.

```ini
file_source /atmosphere/contents/*/
filter /atmosphere/contents/0100000000000008/
```

### Item names

- With `file_source`, an entry is shown as its file name without the extension. Folders keep their full name.
- With other sources, an entry written as `Name - Footer` shows `Name` with `Footer` on the right.

### Grouping

`;grouping=` organizes `file_source` lists under headers. It only applies to `file_source`.

| Value | Header | Item | Footer |
|---|---|---|---|
| `default` | None | File name | |
| `split` | Parent folder | File name | |
| `split2` | Part of the parent folder before ` - ` | Part after ` - ` | File name |
| `split3` | Part of the file name before ` - ` | Part after ` - ` | |
| `split4` | Grandparent folder | File name | Parent folder |
| `split5` | Like `split2` | Like `split2` | None |

```ini
[*Cheats]
;grouping=split2
file_source /switch/.packages/MyPackage/cheats/*/*.txt
```

With folders named `Zelda - 60 FPS` and `Zelda - No Bloom`, the list gets a `Zelda` header with `60 FPS` and `No Bloom` under it.

### Toggle lists

A selection list can also be a list of toggles. Put one source under `on:` and one under `off:`. Entries from the `on:` source are shown ON, entries from the `off:` source OFF. Switching an entry runs the matching part with that entry's placeholders.

```ini
[*Enable Mods]
;mode=toggle
on:
file_source ./mods/enabled/*/
move {file_source} ./mods/disabled/
off:
file_source ./mods/disabled/*/
move {file_source} ./mods/enabled/
```

Filters can go in either part. Add `;toggle_state_condition=` to read each entry's state from a check instead; it can use `{file_source}`, `{file_name}`, `{folder_name}` and `{index}`.

### Forwarders

A forwarder opens another package file as a nested menu. It must be a `[*Name]` section.

```ini
[*Advanced Settings]
;mode=forwarder
package_source ./menus/advanced.ini
```

Any other commands in the section run first, then the file is opened. Keep those commands quick, since the menu waits for them. Inside the opened file, `./` means the folder that file is in.

---

## Command Headers

Command headers go under a section name, before its commands.

### Display

| Header | Meaning |
|---|---|
| `;mode=` | The [item mode](#item-modes). |
| `;footer=` | Footer to show until something else is saved, for example `;footer=Not installed`. Write it without quotes for v2.6.2 and earlier, where a quoted footer is ignored on submenu items. |
| `;footer_highlight=true` | Draw the footer in the highlight color. |
| `;footer_color=` | Footer color. |
| `;text_color=` | Item name color. |
| `;mini=true` | Shorter item. |
| `;selection_mini=true` | Shorter items in the selection list this item opens. |
| `;hold=true` | The user has to hold **A** to run it. The hold time is `Hold Duration` in `Settings > Miscellaneous > Input Settings` (2 seconds by default, 0.5 to 5). Works with default, option, slot and toggle items. |
| `;progress=true` | Show the progress spinner while a toggle runs. |
| `;grouping=` | [Grouping](#grouping) for `file_source` lists. |

Colors (`;text_color=`, `;footer_color=`, `;section_text_color=`, `;info_text_color=`) accept a hex value (`#RRGGBB` or `RRGGBB`) or a theme color name: `text`, `info`, `header`, `warning`, `section`, `on_value`, `off_value`, `healthy_ram`, `neutral_ram`, `bad_ram`, or `default`.

### When to show an item

An item is hidden if any of these don't match. They can be combined.

| Header | Shows the item only when |
|---|---|
| `;system=erista` or `mariko` | The console is that hardware revision. |
| `;ram_size_gb=4` or `8` | The console has that much RAM. |
| `;device_state=handheld` or `docked` | The console is in that state when the menu is built. |
| `;hos_version=` | The firmware matches, for example `>=19.0.0`. Operators: `>=`, `<=`, `>`, `<`. |
| `;ams_version=` | Atmosphère matches, same operators. |
| `;visibility_condition=` | A [check](https://github.com/ppkantorski/Ultrahand-Overlay/wiki/Command-Reference#checks) passes. |

```ini
[Disable sys-clk]
;visibility_condition=module_is_active 00FF0000636C6BFF
module stop 00FF0000636C6BFF
```

A condition is written as the check followed by its arguments. Arguments can be quoted, and system placeholders like `{ams_version}` work. A condition with an unknown check or missing arguments hides the item.

### Toggle state

| Header | Meaning |
|---|---|
| `;toggle_state_condition=` | The toggle shows ON when this check passes. Same format as `;visibility_condition=`. |

### Table headers

| Header | Default | Meaning |
|---|---|---|
| `;alignment=` | `right` | Value column alignment: `left`, `center` or `right`. |
| `;offset=` | `164` | Where the value column starts, in pixels. |
| `;spacing=` | `0` | Extra space between rows. |
| `;start_gap=` | `20` | Space above the table. |
| `;end_gap=` | `11` | Space below the table. `;gap=` is the same. |
| `;wrapping_mode=` | `none` | Long text: `none`, `char`, `word` or `auto`. |
| `;wrapping_indent=true` | `false` | Indent wrapped lines with `└`. |
| `;scrollable=` | `true` | Whether the cursor can scroll through a long table. |
| `;top_pivot=true` | `false` | Give the top of the table a stop for the cursor. |
| `;bottom_pivot=true` | `false` | Give the bottom of the table a stop for the cursor. |
| `;background=` | `true` | Draw the table background. |
| `;bg_color=` | Theme | Background color. Only the RGB is used; transparency follows the theme. |
| `;border=` | `true` | Draw the table border. |
| `;header_indent=true` | `false` | Draw it like a category header: a bar on the left, values right-aligned. Sets offset 164, gaps of 17, and turns scrolling off. |
| `;polling=true` | `false` | Refresh placeholder values about once a second. |
| `;section_text_color=` | Theme | Label column color. |
| `;info_text_color=` | Theme | Value column color. |

### Trackbar headers

| Header | Default | Meaning |
|---|---|---|
| `;min_value=` | `0` | Lowest value. |
| `;max_value=` | `100` | Highest value. |
| `;steps=` | Every whole number | Number of steps, for `step_trackbar`. |
| `;units=` | None | Text after the value, like `%` or `MHz`. |
| `;unlocked=true` | `false` | The slider moves without first pressing **A**. |
| `;on_every_tick=true` | `false` | Run the script on every step while the D-pad is held. |
| `;value=` | Last saved value | Where the bar starts, read each time the menu opens. Takes placeholders. See [Starting at a live value](#starting-at-a-live-value). |
| `;icon=` | None | Icon on the left of the bar: a glyph or a symbol placeholder like `{VOLUME}`. |
| `;show_label=false` | `true` | Hide the label and value, and center the bar in its row. |

---

## Footers and Saved State

Ultrahand keeps a `config.ini` in each package folder. Each item that saves something gets its own section:

```ini
[DNS MITM]
footer=On

[Get Latest Theme Pack]
footer=Installed

[Volume]
index=75
value=75
```

- `;footer=` is only the starting value. It's written to `config.ini` if nothing is saved yet.
- `set-footer` saves a new footer for the item. Quote it if it has spaces: `set-footer 'Up to date'`.
- Toggles save `On` or `Off`. If the script fails, the toggle flips back and the previous state is kept.
- Trackbars save `index` and `value`.
- In an `option` list, the check mark on the chosen entry lasts until Ultrahand closes. To show the choice on the item afterwards, call `set-footer` in the script (usually `set-footer {list_source(*)}` or `set-footer {file_name}`).
- On regular items, the check mark or red X from the last run goes back to the normal footer after 3 seconds. A red X stays until you leave the page.

Read your own values back with `ini_file ./config.ini` and `{ini_file(Section,key)}`, or keep them in a separate file you control.

---

## Hooks

### `boot_package.ini`

`[boot]` runs each time the package is opened.

```ini
[boot]
try:
!path_exists ./config/settings.ini
copy ./defaults/settings.ini ./config/settings.ini
```

It's skipped when:

- `use_boot_package=false` is set for the package in `/config/ultrahand/packages.ini`, or
- quick launch is on for the package and it was opened directly with its launch combo.

`boot_package.ini` is also where `exec <SECTION>` looks when no file is given, so it's a good place for shared routines.

### `exit_package.ini`

`[exit]` runs when the package is closed, unless `use_exit_package=false` is set for it in `packages.ini`.

```ini
[exit]
set-ini-val ./state.ini last closed {timestamp}
```

---

## The Root Package

`/switch/.packages/package.ini` is the root package. Its items appear on the Packages page, below the installed packages. Where exactly depends on `Settings > Miscellaneous > Menu Settings`:

- **Root Package First** puts them above the installed packages.
- **Inline Packages** moves the installed packages to the Overlays page, so the root package's items are the only thing on the Packages page. Its footer then calls it **Controls**, as it also does when no other package is installed.

If the file doesn't start with a header section, Ultrahand adds a `Commands` header above the first item.

A fresh install writes a default root package with these sections:

- **Sleep Mode**, **Shutdown** (hold), and a **Reboot To** submenu with Boot Entry, INI Entry, hekate, hekate UMS and a plain Reboot.
- A **Controls** section with Brightness and Volume sliders (handheld only) and an Airplane Mode toggle.

Updating to v2.6.5 replaces an old default `package.ini` that was never changed (it's matched by its CRC32). A root package you edited is kept as it is.

Root packages have two extra hooks:

| File and section | Runs |
|---|---|
| `/switch/.packages/boot_package.ini` `[on-boot]` | Once, the first time Ultrahand starts after the console boots. |
| `/switch/.packages/boot_package.ini` `[boot]` | When Ultrahand starts, and each time it's opened again after being hidden. |
| `/switch/.packages/exit_package.ini` `[exit]` | When Ultrahand exits. |

`Settings > System > Tools > Restore Root Package` puts the default root package back.

The root package can have its own `lang` folder in `/switch/.packages/lang/`. Its translations apply only to the root package's items and the pages they open, plus the names of the installed packages in the list. See [Translations](#translations).

---

## Translations

Add a `lang` folder with one JSON file per language. Ultrahand loads the file for its current language when the package opens. Keys are the original text and values are the translation.

```json
{
  "Install Theme": "テーマをインストール",
  "Not installed": "未インストール"
}
```

Language codes: `en`, `es`, `fr`, `de`, `ja`, `ko`, `it`, `nl`, `pt`, `ru`, `uk`, `pl`, `zh-cn`, `zh-tw`.

Translations apply to item names, footers, headers, table cells, track bar labels, named step names and notifications. The saved `config.ini` values and the commands still use the original text. Use `{ovl_language}` if a script needs to know the language.

A package's translation comes before Ultrahand's built-in translations. For example, if your `ja.json` translates "Shutdown", your translation is used instead of Ultrahand's. Names that start with icons are still matched, so `[  Shutdown]` uses the translation of "Shutdown" and keeps its icon.

### Package and overlay names

The names in the lists come from outside the packages, so they're translated by two shared folders that use the same JSON format:

| File | Translates |
|---|---|
| `/switch/.packages/lang/<code>.json` | Package names (the `;title=`, or the folder name), and the root package's items |
| `/switch/.overlays/lang/<code>.json` | Overlay names |

The translated names appear in the Overlays and Packages lists, on each item's Settings page (**Y**), and as package titles. "Ultrahand" (the logo) is never translated. If a folder doesn't exist, nothing changes and nothing extra is read.

```json
{
  "Status Monitor": "ステータスモニター",
  "My Package": "マイパッケージ"
}
```

> **Note:** Before v2.6.5, names could be changed with `custom_name` and `custom_version` in `/config/ultrahand/overlays.ini` and `packages.ini`. Those keys are no longer used, and `Settings > System > Tools > Clean System INIs` removes them.

---

## Memory and Buffer Settings

File commands use buffers whose sizes depend on how much memory the overlay has. You can override them in `/config/ultrahand/config.ini` under `[memory]`. Values are in bytes and are read each time a script starts. The defaults suit almost every package; only raise them if large copies or downloads are slow and you have memory to spare.

| Key | Used by | Default (6 MB overlay memory) |
|---|---|---|
| `copy_buffer_size` | Copying files | 262144 |
| `unzip_read_buffer` | `unzip` | 262144 |
| `unzip_write_buffer` | `unzip` | 131072 |
| `download_read_buffer` | `download` | 131072 |
| `download_write_buffer` | `download` | 131072 |
| `hex_buffer_size` | Hex commands and `{hex_file(...)}` | 32768 |

Above 8 MB of overlay memory the copy, unzip and download defaults are larger, and at 4 MB they're smaller.

---

## Complete Example

```ini
;title=Example Package
;version=1.2.0
;creator=YourName
;about=Shows the common building blocks of a package.
;color=#7AA2F7
;show_widget=true

[@Main]

[Package Info]

[Status]
;mode=table
;polling=true
'Atmosphère' = '{ams_version}'
'Firmware' = '{hos_version}'
'IP' = '{local_ip}'

[Settings]
[DNS MITM]
;mode=toggle
;toggle_state_condition=matching_ini_val /atmosphere/config/system_settings.ini atmosphere enable_dns_mitm u8!0x1
on:
set-ini-val /atmosphere/config/system_settings.ini atmosphere enable_dns_mitm u8!0x1
off:
set-ini-val /atmosphere/config/system_settings.ini atmosphere enable_dns_mitm u8!0x0

[Volume]
;mode=trackbar
;units=%
;icon={VOLUME}
;on_every_tick=true
;value={volume}
volume {value}

[*Reboot To]
;mode=option
;hold=true
list_source '(hekate, UMS)'
reboot {list_source(*)}

[@Downloads]

[Updates]
[Get Latest Theme Pack]
;footer=Not installed
try:
download https://example.com/themes.zip ./downloads/
unzip ./downloads/themes.zip /themes/
delete ./downloads/themes.zip
set-footer Installed
notify 'Theme pack installed'
try:
delete ./downloads/themes.zip
force_failure

[*Install Theme]
;mode=option
file_source /themes/*.ini
copy {file_source} /config/ultrahand/theme.ini
set-footer {file_name}
refresh theme
```

---

*Commands, checks and placeholders are listed in the [Command Reference](https://github.com/ppkantorski/Ultrahand-Overlay/wiki/Command-Reference). More examples are in [Ultrahand-Packages](https://github.com/ppkantorski/Ultrahand-Packages).*
