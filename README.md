# Screen Layout

[Support on Ko-fi](https://ko-fi.com/gzred)

A self-contained Python app for saving and restoring Windows application layouts
across virtual desktops and physical monitors.

## Run

Use 64-bit Python for Windows with Tkinter:

```powershell
python "Screen Layout.py"
```

No pip dependencies or separate helper folder are required. Save your layout once;
the app creates `Screen Layout.json` beside the script. An empty example is included.
Keep that generated config private: it contains application paths, window titles,
screen identifiers and launch commands.

## Features

- Save window positions/sizes, virtual desktops and minimized/maximized states.
- **Open + restore:** relaunch configured missing apps and restore placement.
- **Restore positions only:** move existing windows; never launch closed apps.
- Physical monitor identity and relative positions survive display renumbering.
- Missing or ambiguous screens/instances are skipped instead of guessed.
- Normal and Sandboxie installations have separate launchers.
- Steam games are launched through the matching Steam installation when detected.
- Optional restore at sign-in, initially disabled.
- Top-right moon/sun checkbox with a saved theme preference.

Command-line options: `--save`, `--preview`, `--restore`, `--positions-only`,
`--preview --positions-only`.

The existing VirtualDesktopAccessor native helper is embedded, integrity-checked
and automatically unpacked into `%LOCALAPPDATA%/Screen Layout/cache` at runtime.
Its upstream copyright and license are in `THIRD_PARTY_LICENSES.txt`.
Source: https://github.com/Ciantic/VirtualDesktopAccessor

## Limits

Windows 11 virtual desktop compatibility depends on the embedded helper and may
require an update after Windows changes. 64-bit Windows/Python are required.
Monitor resolution/scaling are recorded but never changed. Pixel sizes are kept.
Game connections, unsaved documents, tabs and in-game panels are not restored.
Some apps reject placement changes or require matching administrator privileges.
An end-to-end reboot test is recommended before enabling automatic sign-in restore.

Runs entirely locally; no AI service, account or usage credits are needed.
