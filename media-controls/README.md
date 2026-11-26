# Media Controls

Show controls and information for the currently playing media in the GNOME Shell panel.

Maintained fork of [cliffniff/media-controls](https://github.com/cliffniff/media-controls),
kept working on current Fedora / GNOME Shell releases.

| | |
|---|---|
| UUID | `mediacontrols@cliffniff.github.com` |
| Version | 2.4.6 |
| Supported GNOME Shell | 45 – 51 (Fedora 41 – 45) |
| License | MIT (see [LICENSE](./LICENSE)) |

## Features

- Panel button with player icon, track label and playback controls
- Full controls: play/pause, next/previous, loop, shuffle, seek
- Popup menu with album art and a seek slider
- Per-mouse-button actions (left/middle/right/scroll), configurable
- Scrolling label animation with adjustable speed and pause
- Element and label ordering, fixed label width, icon colouring
- Player blacklist
- Optional hiding of GNOME's built-in media notification
- Configurable panel position and index

## Installation

### From source (recommended for this fork)

```bash
# Prerequisites: pnpm and glib2-devel (for glib-compile-resources)
sudo dnf install pnpm glib2-devel

pnpm install
pnpm run build
pnpm run ext:install
```

Then restart GNOME Shell so it picks up the new extension metadata, and enable:

```bash
pnpm run ext:enable
```

**Restarting the shell:** on Wayland (the Fedora default) Alt+F2 → `r` does *not* work.
Log out and back in, or run `killall -3 gnome-shell`. On X11, Alt+F2 → `r` works.

GNOME Shell caches extension metadata at startup, so a freshly installed build still
reports as "Out of Date" until the shell restarts. This is expected, not a build error.

### From extensions.gnome.org

The e.g.o listing is upstream's and may lag behind this fork. Prefer building from
source for the supported Shell versions.

## Usage

Open the extension preferences to configure it:

```bash
pnpm run ext:prefs
```

Settings cover panel elements and their order, labels, icon appearance, mouse actions,
scroll behaviour, keyboard shortcut, panel position, the player blacklist, and whether to
hide GNOME's built-in media notification.

## Development

The project uses [pnpm](https://pnpm.io/) for package management and script execution.

### Scripts

| Command | What it does |
|---------|--------------|
| `pnpm run build` | Clean, copy sources, compile the gresource, pack the `.zip` into `dist/builds/` |
| `pnpm run debug` | Run a nested GNOME Shell session for debugging |
| `pnpm run format` | Format sources with Prettier |
| `pnpm run translations` | Re-extract and merge translation files |
| `pnpm run ext:install` | Install the built `.zip` |
| `pnpm run ext:uninstall` | Uninstall the extension |
| `pnpm run ext:enable` / `ext:disable` | Toggle the extension |
| `pnpm run ext:prefs` | Open the preferences window |

There is no `pnpm release` script; `pnpm run build` is the only build.

### Project layout

```
src/                    Extension source
  extension.js          Entry point: player discovery, panel button lifecycle
  prefs.js              Preferences window
  metadata.json         UUID, name, version, supported shell-version
  helpers/shell/        PanelButton, PlayerProxy, MenuSlider, ScrollingLabel
  helpers/prefs/        Preferences widgets
  types/                Enums and D-Bus type definitions
  utils/                Shared helpers (shell-only vs prefs-only)
assets/                 Gresource manifest, gschema, .ui files, translations, images
dist/                   Build output (gitignored)
```

### Testing a change

`pnpm run debug` starts a nested shell, but it only shows the extension if that shell
sees an installed copy. For a reliable check against a specific Shell version — and to
prove the panel button actually builds rather than merely loading — see the nested-shell
harness in the [collection README](../README.md#3-test-in-a-nested-shell--do-not-trust-enabled).

## Reporting issues

Include your extension version, GNOME Shell version, distribution, and a screenshot if
possible. For runtime failures, attach the relevant output of:

```bash
journalctl --user -b -o cat | grep -i 'media controls'
```

## Updating for a new GNOME Shell release

The full procedure — extracting the Shell's real JS from `libshell-NN.so`, the nested-shell
verification harness, and a table of known API breakages — lives in the
[collection README](../README.md#updating-an-extension-for-a-new-gnome-shell-release).

Checklist for this extension specifically:

1. Add the new major to `shell-version` in `src/metadata.json`.
2. Bump `version-name`.
3. Grep the extension for Shell APIs and confirm each still exists:
   `St.BoxLayout` orientation, `PopupMenu.PopupBaseMenuItem`, `PanelMenu.Button`,
   `Mpris.MprisSource`, `Main.panel.statusArea`.
4. Run the nested-shell harness with a fake MPRIS player and confirm zero `CRITICAL` and
   zero `JS ERROR` lines across an add-player → remove-player cycle.
5. Rebuild, reinstall, restart the shell, then verify in the live session.

## Credits

Forked from [cliffniff/media-controls](https://github.com/cliffniff/media-controls)
(originally by Marcus Heine). Translation files and feature set are inherited from upstream.
