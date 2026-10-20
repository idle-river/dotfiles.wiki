# 🏠 Dotfiles Wiki

> A memory refresher: how everything fits together, what each piece does, and where to change it.
> The [README](https://github.com/pure-sagacity/dotfiles#readme) is the quick glance — this wiki is the reference.

## 🧭 Where do I look?

| I want to… | Go to |
|---|---|
| Remember which folder holds what | [📁 Repository Layout](Repository-Layout) |
| Understand how the Nix config is wired together | [❄️ Nix Configuration](Nix-Configuration) |
| Switch a language or toolchain on/off | [🎛️ Configuration Options](Configuration-Options) |
| Remember what a package is for | [📦 Packages](Packages) |
| Recall an alias, function, or env var | [🐟 Shell & Aliases](Shell-and-Aliases) |
| Recall terminal / tmux / editor / jj setup | [🖥️ Terminal & Editors](Terminal-and-Editors) |
| Recall a window-manager keybinding | [🪟 AeroSpace](AeroSpace) |

## 🗺️ How it fits together

```mermaid
flowchart TD
    flake["flake.nix<br/>inputs + host MacBook-Pro"] --> conf["configuration.nix<br/>⭐ feature toggles"]
    conf --> core["modules/core<br/>nix, shell, fonts, macOS defaults"]
    conf --> pkgs["modules/packages<br/>system packages by category"]
    conf --> dev["modules/development<br/>macbook.development.*"]
    conf --> aero["modules/aerospace"]
    conf --> brew["brew.nix<br/>Homebrew brews & casks"]
    stow["GNU Stow"] --> dots["~/.config/*<br/>fish, ghostty, nvim, tmux, zed, jj ..."]
```

Two separate mechanisms, on purpose:

- **Nix / nix-darwin** installs software and sets macOS + system settings → [Nix Configuration](Nix-Configuration)
- **Stow** symlinks the *app* configs (fish, nvim, tmux, …) from this repo into `~/.config` → [Repository Layout](Repository-Layout)

## ⚡ Cheat sheet

| Command | What it does |
|---|---|
| `nrs` | Apply the system config (`darwin-rebuild switch`) |
| `update` | Update flake inputs (`flake.lock`) |
| `upgrade` | `update` + `nrs` |
| `check` | `nix flake check` |
| `clean` | Garbage-collect the Nix store |
| `try <pkg…>` | Temporary shell with nixpkgs packages |

Full list: [Shell & Aliases](Shell-and-Aliases).

## ✅ Before you rebuild

1. `git add` any **new** `.nix` file — flakes ignore untracked files.
2. Run `nix flake check` (alias `check`) or `darwin-rebuild build` first if you changed a lot.
3. Then `nrs`.

## 🧩 Adding things

| I want to add… | Do this |
|---|---|
| A CLI tool / GUI app | Put it in the matching file under `modules/packages/` — see [Packages](Packages) |
| A whole language toolchain | New module in `modules/development/` + an option — see [Configuration Options](Configuration-Options#-adding-a-new-option) |
| A macOS cask | Add it to `brew.nix` |
| An app's config files | Add a folder under `.config/`, then `stow .` |
