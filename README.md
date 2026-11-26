# Fedora Extension Collection

A collection of GNOME Shell extensions for Fedora, maintained as an updated fork of
abandoned upstream projects.

## Projects

| Extension | Description | Shell support | License |
|-----------|-------------|---------------|---------|
| [media-controls](./media-controls) | Show controls and information of the currently playing media in the panel | 45 – 51 | MIT |

## Adding New Projects

Each project lives in its own subdirectory with its own build toolchain and dependencies.

---

# Updating an Extension for a New GNOME Shell Release

Fedora ships GNOME Shell majors quickly, and extension breakage is almost never the
version string in `metadata.json`. Work through this in order.

## 1. Find out what the new Shell actually changed

GNOME Shell's own JavaScript is **not** shipped as `.js` files on Fedora. It is embedded
in `/usr/lib64/gnome-shell/libshell-NN.so` as GVariant `(uuay)` entries. Extract it and
read the real sources instead of guessing from release notes:

```bash
python3 - <<'PY'
import re, os
path = '/usr/lib64/gnome-shell/libshell-51.so'   # change to the new major
out  = './shell_src'
os.makedirs(out, exist_ok=True)
d = open(path, 'rb').read()
# Each entry is: (uuay)NAME.js\0 ... <u32 size>\0\0\0\0 <source bytes>
pos = [(m.start(), m.end(), m.group(1).decode())
       for m in re.finditer(rb'\(uuay\)([A-Za-z0-9_\-]+\.js)\x00+', d)]
for i, (s, e, name) in enumerate(pos):
    end = pos[i + 1][0] if i + 1 < len(pos) else len(d)
    m2 = re.search(rb'(import |//|/\*\*)', d[e:e + 800])
    if not m2:
        continue
    try:
        text = d[e + m2.start():end - 3].decode('utf-8')
    except UnicodeDecodeError:
        continue
    open(os.path.join(out, name), 'w').write(text)
PY
```

Then diff your assumptions against that tree:

```bash
# Every symbol the extension imports or calls
grep -rn "resource:///org/gnome/shell" media-controls/src

# Does the new shell still export what you use?
grep -n "^export" shell_src/mpris.js shell_src/slider.js shell_src/panelMenu.js

# Did the shell itself stop calling an API you rely on?
grep -rn "set_vertical" shell_src/        # empty == the API is gone
```

Rule: confirm a symbol **exists** before assuming your code is fine, and confirm it is
**absent** before rewriting around it.

## 2. Update `metadata.json`

Add the new major to `shell-version`:

```json
"shell-version": ["45", "46", "47", "48", "49", "50", "51"]
```

This is a plain `startsWith(major)` check in `extensionSystem.js` (`_isOutOfDate`). It is
the *only* thing that makes the extension report "Out of Date", and fixing it alone does
**not** mean the extension works.

## 3. Test in a nested shell — do not trust "Enabled"

`gnome-extensions info` reads a cache built when the shell started, so it keeps saying
`OUT OF DATE` after a reinstall. `ReloadExtension` is advertised on D-Bus but **not
implemented**, and `org.gnome.Shell.Eval` returns `(false, '')` unless
`global.context.unsafe_mode` is set. Run a throwaway shell instead:

```bash
EXT_HOME=/tmp/ext-test
UUID=mediacontrols@cliffniff.github.com

export XDG_DATA_HOME=$EXT_HOME/data  XDG_CONFIG_HOME=$EXT_HOME/config
export XDG_CACHE_HOME=$EXT_HOME/cache XDG_STATE_HOME=$EXT_HOME/state
mkdir -p $XDG_DATA_HOME/gnome-shell/extensions $XDG_CONFIG_HOME/glib-2.0/settings

unzip -q -o "media-controls/dist/builds/$UUID.shell-extension.zip" \
      -d "$XDG_DATA_HOME/gnome-shell/extensions/$UUID"

# The pack ships a .gschema.xml; the extension needs a compiled one beside it
EXTDIR="$XDG_DATA_HOME/gnome-shell/extensions/$UUID"
mkdir -p "$EXTDIR/schemas"
cp "$EXTDIR"/*.gschema.xml "$EXTDIR/schemas/"
glib-compile-schemas "$EXTDIR/schemas"

printf "[org/gnome/shell]\nenabled-extensions=['%s']\ndisable-user-extensions=false\n" \
  "$UUID" > "$XDG_CONFIG_HOME/glib-2.0/settings/keyfile"
export GSETTINGS_BACKEND=keyfile
export GSETTINGS_KEYFILE="$XDG_CONFIG_HOME/glib-2.0/settings/keyfile"

timeout 100 dbus-run-session -- bash -c '
  /usr/bin/python3 fake_mpris.py &     # a fake org.mpris.MediaPlayer2.*
  sleep 2
  G_MESSAGES_DEBUG=all gnome-shell --headless --wayland --no-x11 \
      --virtual-monitor 1280x800 > probe.log 2>&1 &
  sleep 30
  kill %1 %2'
```

Two things that waste the most time:

- **`G_MESSAGES_DEBUG=all` is required.** Extension `console.debug` output goes to GLib
  logging, not stderr. Without it you see nothing and wrongly conclude the extension
  never loaded.
- **A fake MPRIS player is required.** `state: 1.0` (enabled) with an empty `error` is not
  proof of anything — this extension can be enabled and still fail the moment a real
  player appears. Drive a player and confirm the whole widget tree gets built.

Pass condition is a clean full cycle in the log:

```
Enabled
Adding player: org.mpris.MediaPlayer2.FakePlayer
Chosen player: org.mpris.MediaPlayer2.FakePlayer
Adding panel button
Added icon / label / controls
Added menu players / menu labels / menu controls / menu image
Removing player: org.mpris.MediaPlayer2.FakePlayer
Removing panel button
```

with `grep -c CRITICAL probe.log` and `grep -icE 'JS ERROR|TypeError|ReferenceError'`
both returning `0`.

Note: standalone `gjs` cannot probe `St`/`Clutter` — it has no Clutter context and bails
on `_clutter_context_get_default`. Probe from inside the nested shell.

## 4. Known breakages by release

### Shell 51 (Fedora 45)

| Broken | Replacement |
|--------|-------------|
| `St.BoxLayout.set_vertical()` | `orientation: Clutter.Orientation.VERTICAL` |
| `St.BoxLayout({vertical: true})` | `orientation: Clutter.Orientation.VERTICAL` |
| `Mpris.MediaSection` | `Mpris.MprisSource` |
| `_messageList._mediaSection` | `_messageList._messageView._mediaSource` (`ui/messageList.js`) |
| Manually destroying child actors in a `destroy` handler | Clutter disposes children; only null the references |

`PopupBaseMenuItem` needs special care: its `_init` runs `Params.parse` against a fixed key
list, so it rejects **both** `vertical` and `orientation` in the constructor. Construct it
plain and assign the property afterwards:

```js
this.menuBox = new PopupMenu.PopupBaseMenuItem({ style_class: "...", activate: false });
this.menuBox.orientation = Clutter.Orientation.VERTICAL;
```

## 5. Lifecycle rules for newer shells

`destroy()` is synchronous. Any callback that runs afterwards and touches the actor
throws `has been already disposed`. Patterns that keep it clean:

- Override `destroy()` to set an `isTornDown` flag **before** `super.destroy()`, and
  return early from every mutator (`updateWidgets`) when the flag is set. Make repeated
  `destroy()` calls no-ops.
- In `removePanelButton()`, null the reference **before** calling `destroy()`, so later
  `if (this.panelBtn != null)` checks never see a half-disposed actor.
- Order state changes so `setActivePlayer()` (which may destroy the button) runs
  **before** `this.panelBtn?.updateWidgets(...)`, then refresh only if it survived.

## 6. Build and install

```bash
cd media-controls
pnpm run build
gnome-extensions install --force \
  dist/builds/mediacontrols@cliffniff.github.com.shell-extension.zip
```

`gnome-extensions install` prints nothing on success — read the installed
`metadata.json` to confirm. The running shell keeps stale metadata until it restarts:
log out/in, or `killall -3 gnome-shell` on Wayland. Bump `version-name` in
`src/metadata.json` so the update is visible in Extension Manager.

## License

Each project retains its original license. See the `LICENSE` file in each project
directory; the `License` row in the table above lists the current value.
