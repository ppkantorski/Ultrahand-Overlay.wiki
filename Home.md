# Ultrahand Overlay Wiki

Ultrahand is an overlay menu for the Nintendo Switch. It opens on top of whatever is running, including games, and does two things:

- **Launches overlays.** It replaces Tesla Menu, so existing Tesla `.ovl` overlays work as they are.
- **Runs packages.** A package is a folder with a `package.ini` written in **UltraScript**, Ultrahand's command language. Each section becomes a menu item: toggles, sliders, lists, tables and buttons. Packages can copy and edit files, download and unzip, patch binaries, change system settings, reboot into hekate entries, and a lot more.

This wiki is mainly for people writing packages. It's current as of **v2.6.5**.

---

## Pages

| Page | What's in it |
|---|---|
| [Package Reference](https://github.com/ppkantorski/Ultrahand-Overlay/wiki/Package-Reference) | How a package is laid out: headers, how sections become menu items, item modes, selection lists, command headers, saved state, boot and exit hooks, translations, and a full example. |
| [Command Reference](https://github.com/ppkantorski/Ultrahand-Overlay/wiki/Command-Reference) | The UltraScript language: every command, check and placeholder, and how a script runs: `try:` blocks, `erista:`/`mariko:`, and which commands can fail. |

New to packages? Read the Package Reference first, then keep the Command Reference open while you write.

---

## Installing

You need a Switch running Atmosphère on firmware 16.0.0 or newer.

1. Download [`sdout.zip`](https://github.com/ppkantorski/Ultrahand-Overlay/releases/latest/download/sdout.zip) from the latest release.
2. Extract it to the root of your SD card. It includes Ultrahand (`/switch/.overlays/ovlmenu.ovl`) and [nx-ovlloader](https://github.com/ppkantorski/nx-ovlloader), which Ultrahand needs to run.
3. Reboot.

Installing Ultrahand replaces Tesla Menu if you had it, since both use `ovlmenu.ovl`.

---

## Using Ultrahand

Press **ZL + ZR + D-pad Down** to open it. Tesla's default combo also works, and you can change the combo in the settings. With `Swipe to Open` on, you can also swipe in from the edge of the screen.

| Button | What it does |
|---|---|
| D-pad left / right | Switch between the Overlays and Packages pages (see below) |
| **A** | Open an overlay or package, or run a command |
| **B** | Go back |
| **-** | Show a command's script before running it |
| **+** | Open Ultrahand's settings (from the main menu) |
| **X** | Star an overlay or package so it sorts to the top |
| **Y** | Settings for the overlay or package under the cursor (launch combo, priority, hooks and so on) |

While a command is running, **X** hides the overlay and the command keeps going in the background.

`Settings > Miscellaneous > Menu Settings` changes how the main pages are laid out:

- **Inline Packages** lists your packages under the overlays on the first page. The second page then holds only the root package's commands, and its footer calls it **Controls**.
- **Root Package First** puts the root package's commands above your packages instead of below them.
- **Page Swap** puts the Packages page first.
- **Single Page** shows only the first page.

---

## Translating Names

Ultrahand's own text follows its language setting. Names that come from packages and overlays can be translated too, with a `lang` folder holding one JSON file per language (`en.json`, `ja.json` and so on):

| Folder | Translates |
|---|---|
| `/switch/.packages/MyPackage/lang/` | Everything inside that package (see [Translations](https://github.com/ppkantorski/Ultrahand-Overlay/wiki/Package-Reference#translations)) |
| `/switch/.packages/lang/` | Package names in the list, and the root package's commands |
| `/switch/.overlays/lang/` | Overlay names in the list |

Translated names are also used on each item's Settings page (**Y**) and as package titles. "Ultrahand" itself is never translated.

---

## Your First Package

Create `/switch/.packages/Hello/package.ini`:

```ini
;title=Hello
;version=1.0.0
;creator=You

[Tools]
[Make a Test Folder]
mkdir /hello_test/
set-footer Done

[Reboot to hekate]
;hold=true
reboot hekate
```

Open Ultrahand, go to Packages, and open **Hello**. `Tools` shows up as a header with two items under it. The reboot item has to be held, so it can't be triggered by accident.

From there, the [Package Reference](https://github.com/ppkantorski/Ultrahand-Overlay/wiki/Package-Reference) covers toggles, sliders, selection lists and tables, and the [Command Reference](https://github.com/ppkantorski/Ultrahand-Overlay/wiki/Command-Reference) lists everything a script can do.

---

## Where Things Live

| Path | What it is |
|---|---|
| `/switch/.overlays/` | Overlays (`.ovl`). Ultrahand itself is `ovlmenu.ovl`. |
| `/switch/.packages/` | Packages, one folder each. |
| `/switch/.packages/package.ini` | The root package. Its items appear on the Packages page below your packages (or above them, with Root Package First). |
| `/switch/.packages/lang/`, `/switch/.overlays/lang/` | Translations for package and overlay names, and the root package's commands. |
| `/config/ultrahand/config.ini` | Ultrahand's settings. |
| `/config/ultrahand/overlays.ini`, `packages.ini` | Per-overlay and per-package settings (combos, priority, hooks). |
| `/config/ultrahand/themes/`, `wallpapers/`, `lang/` | Themes, wallpapers and Ultrahand's own translations. |

---

## Example Packages

- [examples](https://github.com/ppkantorski/Ultrahand-Overlay/tree/main/examples) in this repository
- [Ultrahand-Packages](https://github.com/ppkantorski/Ultrahand-Packages) from the community

Reading a real package next to the reference pages is often the quickest way to learn.

---

## Help and Contributing

Found a bug or have an idea? Open an [issue](https://github.com/ppkantorski/Ultrahand-Overlay/issues) or a [pull request](https://github.com/ppkantorski/Ultrahand-Overlay/pulls). You can also find the project on [GBAtemp](https://gbatemp.net/threads/ultrahand-overlay-the-fully-craft-able-overlay-executor.633560/).

If something in this wiki doesn't match what Ultrahand actually does, please open an issue about that too.
