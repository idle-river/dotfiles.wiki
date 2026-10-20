# 🪟 AeroSpace

← [Home](Home)

[AeroSpace](https://nikitabobko.github.io/AeroSpace/guide) is the tiling window manager. In every binding below, **`alt` = Option (⌥)**. Full command reference: [AeroSpace commands](https://nikitabobko.github.io/AeroSpace/commands).

## ⌨️ Main mode

### Focus & move (vim keys)

| Keys | Action |
|---|---|
| `alt` + `h` `j` `k` `l` | Focus left / down / up / right |
| `alt` + `shift` + `h` `j` `k` `l` | **Move** the window left / down / up / right |

### Layout & resizing

| Keys | Action |
|---|---|
| `alt` + `/` | Tiles layout (toggles horizontal / vertical) |
| `alt` + `,` | Accordion layout (toggles horizontal / vertical) |
| `alt` + `-` | Resize smaller (smart, −50) |
| `alt` + `=` | Resize larger (smart, +50) |

### Workspaces

| Keys | Action |
|---|---|
| `alt` + `1`–`5` | Go to workspace 1–5 |
| `alt` + `shift` + `1`–`5` | Send the focused window to workspace 1–5 |
| `alt` + `tab` | Jump back to the previous workspace |
| `alt` + `shift` + `tab` | Move the workspace to the next monitor (wraps around) |

### Modes

| Keys | Action |
|---|---|
| `alt` + `shift` + `;` | Enter **service mode** |

## 🛠️ Service mode

Enter with `alt` + `shift` + `;`. Every action returns you to main mode.

| Keys | Action |
|---|---|
| `esc` | Reload config |
| `r` | Flatten the workspace tree (reset a messy layout) |
| `f` | Toggle floating / tiling for the window |
| `backspace` | Close every window except the current one |
| `alt` + `shift` + `h` `j` `k` `l` | Join the window with its neighbour (left / down / up / right) |

> ℹ️ Service mode is defined in `.aerospace.toml`. The Nix module currently only has the entry binding — see below.

## 📐 Behaviour

| Setting | Value |
|---|---|
| Gaps | 5px on every side, inner and outer |
| Default layout | Tiles |
| Accordion padding | 30 |
| Normalization | Flatten nested containers, flip opposite orientation of nested containers |
| Ghostty windows | Always forced to tiling layout |

Only in `.aerospace.toml`: start at login, workspaces 1–3 are persistent, the mouse jumps to the centre of a newly focused monitor, hidden macOS apps aren't auto-unhidden, and `alt` + `enter` opens a Terminal window via AppleScript.

## 🔀 Two config files

AeroSpace is configured in **two places**:

| Source | Path | Notes |
|---|---|---|
| Nix module | [`modules/aerospace/default.nix`](Nix-Configuration#-modules) | `services.aerospace.settings` — applied by `nrs` |
| Plain TOML | `.aerospace.toml` | Stowed to `~/.aerospace.toml` |

They are **not identical** (see "Only in `.aerospace.toml`" above, plus service mode). I haven't verified which one the running service actually loads, so if a binding you expect isn't working, check which config AeroSpace is using. Consider keeping just one as the source of truth.
