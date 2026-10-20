# 📁 Repository Layout

← [Home](Home)

Everything lives in `~/Dotfiles`. [GNU Stow](https://www.gnu.org/software/stow/) mirrors it into your home directory with symlinks.

## 🌳 The tree

```text
Dotfiles/
├── .aerospace.toml            → ~/.aerospace.toml
├── .gitignore                 # ignores .kube/
├── README.md
└── .config/                   → ~/.config/
    ├── .gitignore             # ignores raycast/
    │
    ├── nix/                   ❄️ the whole system
    │   ├── flake.nix
    │   ├── flake.lock
    │   ├── configuration.nix
    │   ├── brew.nix
    │   └── modules/
    │       ├── core/          default.nix, system.nix
    │       ├── packages/      default, cli, network, security,
    │       │                  containers, apps, flake-apps
    │       ├── development/   options, basic, rust, c, python,
    │       │                  go, js, zig, arduino
    │       ├── aerospace/
    │       └── tailscale/     (not imported — see below)
    │
    ├── fish/                  🐟 config.fish, functions/, conf.d/
    ├── ghostty/               🖥️ config, shaders/, themes/
    ├── nvim/                  ✏️ LazyVim
    ├── tmux/                  🧵 tmux.conf
    ├── zed/                   ✏️ settings, keymap, tasks, themes
    ├── jj/  git/              🌿 version control
    ├── herdr/  secretspec/  clonee/
    └── btop/  gh/  kubectl/  containers/  opencode/  ...
```

## 🔗 How Stow maps it

`stow .` run from `~/Dotfiles` treats the **parent directory** (`~`) as the target:

| In the repo | Becomes |
|---|---|
| `~/Dotfiles/.config/fish/` | `~/.config/fish/` |
| `~/Dotfiles/.config/nvim/` | `~/.config/nvim/` |
| `~/Dotfiles/.aerospace.toml` | `~/.aerospace.toml` |

Stow skips `README.*` and `.git*` by default, so those aren't linked.

> 💡 **Editing a config** edits the repo file directly (it's a symlink), so changes show up in `git status` immediately.

## ➕ Adding a new config

1. Create `~/Dotfiles/.config/<tool>/` and move the tool's files in.
2. Run `stow .` from `~/Dotfiles`.
3. Check that `~/.config/<tool>` is now a symlink.
4. Keep secrets out — add the folder to `.config/.gitignore` if it holds any (like `raycast/` does).

## 🧩 Where does each kind of change go?

| Change | File |
|---|---|
| Turn a toolchain on/off | `.config/nix/configuration.nix` |
| Install a package | `.config/nix/modules/packages/*.nix` |
| Install a Homebrew cask | `.config/nix/brew.nix` |
| macOS Dock / Finder / trackpad defaults | `.config/nix/modules/core/system.nix` |
| Nix daemon settings, shell, fonts, sudo Touch ID | `.config/nix/modules/core/default.nix` |
| Alias / function | `.config/fish/config.fish` or `.config/fish/functions/` |

## ⚠️ Loose ends worth remembering

- **`modules/tailscale/` is not imported** by `configuration.nix`, so `services.tailscale.enable` is *not* active. The `tailscale` CLI and `tailscale-gui` packages are installed separately via [`modules/packages/network.nix`](Packages#-network).
- **`.aerospace.toml` and `modules/aerospace/`** both define AeroSpace config — see [AeroSpace](AeroSpace#-two-config-files).
- **History:** packages used to live in one big `packages.nix`; they're now split by category under `modules/packages/`.
