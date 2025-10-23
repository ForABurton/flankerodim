# flankerodim

`flankerodim` is a small Bash script fragment (for source-ing or .bashrc use) for people still running **X11** with a **three-monitor setup** — one center display and two flanking side displays — who like to **dim their peripheral or focal monitors sharply but not turn them off**, especially **late at night**.

It’s a quick, simple tool that uses `xrandr` to apply **software brightness** adjustments per monitor, without touching hardware brightness keys or vendor-specific backlight subsystems.

---

## ✨ Overview

This script provides a convenient way to set different brightness levels on your central and side monitors via `xrandr`.  
It’s designed for niche setups where users want to maintain visibility while shifting visual focus — for example, keeping the central display bright and dimming the flankers for nighttime work, or the opposite for immersive side content.

---

## 🧩 Features

- Lightweight, single-file Bash utility (no dependencies beyond standard UNIX tools)
- Three simple **presets** for multi-monitor brightness control:
  - `normal` – all monitors equally bright  
  - `centeronly` – center bright, sides dim  
  - `flankeronly` – sides bright, center dim
- Adjustable brightness levels through command line or environment variables
- Optional `--autocenter` mode to auto-detect the middle monitor
- Verbose mode for debugging and transparency
- Purely software-based (`xrandr --brightness`)

---

## 🧠 Usage

```bash
flankerodim [options]
```

### Common Options

| Option | Description |
|---------|-------------|
| `--preset <name>` | Select a preset (`normal`, `centeronly`, or `flankeronly`) |
| `--main <val>` | Brightness for the central display (0.0–1.0) |
| `--sides <val>` | Brightness for the flank displays (0.0–1.0) |
| `--central <name>` | Name of the central monitor (e.g. `HDMI-0`) |
| `--flanks <m1,m2,...>` | Comma-separated list of side monitors |
| `--autocenter` | Automatically detect the center monitor by geometry |
| `--verbose` | Show detailed information |
| `--help` | Display usage information |

---

## 💡 Examples

```bash
# Brighten center, dim sides
flankerodim --preset centeronly

# Brighten sides, dim center
flankerodim --preset flankeronly

# Equal brightness on all screens
flankerodim --preset normal

# Manual brightness configuration
flankerodim --main 0.9 --sides 0.3 --central HDMI-0 --flanks DP-3,DP-5

# Auto-detect central display and use a preset
flankerodim --autocenter --preset normal
```

---

## 🧾 Environment Variables

These can be exported in your shell profile to set default levels or layouts.

| Variable | Description | Example |
|-----------|-------------|----------|
| `FLANKERODIM_CENTERONLY_MAIN` | Center brightness for `centeronly` preset | `0.95` |
| `FLANKERODIM_CENTERONLY_SIDES` | Side brightness for `centeronly` preset | `0.05` |
| `FLANKERODIM_FLANKERONLY_MAIN` | Center brightness for `flankeronly` preset | `0.05` |
| `FLANKERODIM_FLANKERONLY_SIDES` | Side brightness for `flankeronly` preset | `0.95` |
| `FLANKERODIM_NORMAL_MAIN` | Center brightness for `normal` preset | `0.85` |
| `FLANKERODIM_NORMAL_SIDES` | Side brightness for `normal` preset | `0.85` |
| `FLANKERDIM_X11_CENTRALANDSIDES` | Define layout | `'CENTRAL=HDMI-0 SIDES=DP-3,DP-5'` |

---

## ⚠️ Limitations

- **X11 only.** If your session type is Wayland, the script will abort.
- Uses `xrandr` **software brightness scaling**.  
  It does *not* change hardware brightness via backlight interfaces or key events.
- Requires `xrandr`, `awk`, `sed`, and `bc`.
- Brightness values are clamped between `0.0` and `1.0`. In practice, otherwise you can overdrive these settings. 

---

## 🚧 Possible Future Features

- Preset definitions configurable at the command line or in small manifest files  
- Support for additional brightness control methods, e.g.:
  - Hardware backlight interfaces (`/sys/class/backlight`)
  - DDC/CI or vendor-specific brightness APIs (future Wayland support?)
  - Integration with hotkeys or on-screen controls

---

## 💬 Example Verbose Output

```bash
$ flankerodim --preset centeronly --verbose
Detected monitors: HDMI-0 DP-3 DP-5
Central: HDMI-0 → 0.95
Sides: DP-3 DP-5 → 0.05
Preset: centeronly
```
