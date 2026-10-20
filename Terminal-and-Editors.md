# 🖥️ Terminal & Editors

← [Home](Home)

A consistent **Catppuccin Mocha** look across Ghostty, tmux, and Neovim. Zed uses its own themes.

## 👻 Ghostty
`.config/ghostty/config` · [ghostty.org](https://ghostty.org) (installed via Homebrew cask)

| Setting | Value |
|---|---|
| Theme | Catppuccin Mocha |
| Font | JetBrains Mono NL, size 16 |
| Window | Background blur on, opacity 1, horizontal padding 2 |
| Cursor | Animated "cursor smear" GLSL shader — `shaders/cursor_smear.glsl` |
| Icon | Custom icon `Ghostty.icns` (the path is hard-coded to `/Users/Maaz/.config/ghostty/`) |

Ghostty windows are forced to tiling by [AeroSpace](AeroSpace).

## 🧵 tmux
`.config/tmux/tmux.conf` · plugin manager: [TPM](https://github.com/tmux-plugins/tpm)

| Setting | Effect |
|---|---|
| True colour | `terminal-overrides` for `xterm*` |
| Splits | `"` and `%` open new panes **in the current directory** |
| Mouse | On |
| Numbering | Windows and panes start at **1**; windows renumber when one closes |
| Theme | [Catppuccin](https://github.com/catppuccin/tmux), flavor `mocha` |
| Plugins | [`tpm`](https://github.com/tmux-plugins/tpm), [`tmux-yank`](https://github.com/tmux-plugins/tmux-yank), [`tmux-sensible`](https://github.com/tmux-plugins/tmux-sensible) |

> 💡 The prefix is still the default **`Ctrl-b`**. Plugins are fetched by TPM, not Nix: after a fresh setup, press `prefix` + `I` to install them.
> The Catppuccin theme is loaded from `~/.config/tmux/plugins/catppuccin/tmux`, so that checkout needs to exist for the theme to appear.

## ✏️ Neovim
`.config/nvim/` · built on [LazyVim](https://www.lazyvim.org) · alias `v`

```text
nvim/
├── init.lua
├── lazyvim.json          # which LazyVim extras are enabled
└── lua/
    ├── config/           # autocmds, keymaps, lazy, options (keymaps/options currently empty)
    └── plugins/
        ├── catppuccin.lua  # Mocha, transparent background
        ├── lsp.lua         # yamlls tweaks + nixd
        └── example.lua
```

**Notable customisation**

- **Catppuccin Mocha** with a transparent background (the colorscheme override line is commented out, so LazyVim's default applies unless you enable it).
- **YAML:** `yamlls` has schema auto-detection cleared and completion turned off, so Kubernetes schemas don't get in the way.
- **Nix:** `nixd` language server, formatting with `nixfmt`.

**LazyVim extras enabled**

| Area | Extras |
|---|---|
| Languages | Go, Python, Rust, Zig, TypeScript (+ `tsgo`), Nix, CMake, Docker, JSON, TOML, Markdown, Git, Tailwind |
| Formatting / linting | Prettier, ESLint |
| Editing | Yanky (yank history), Dial (smarter `Ctrl-a`/`Ctrl-x`), mini-hipatterns |
| Utilities | `util.gh` (GitHub), `util.dot` |

## ⚡ Zed
`.config/zed/` · [docs](https://zed.dev/docs/configuring-zed) · command is `zed` via the `zedCompat` shim

| Setting | Value |
|---|---|
| Theme | Dark: **Tokyo Night** · Light: **Ayu Light** · icons: Catppuccin Mocha |
| Fonts | UI 19, buffer 15 |
| Saving | Format on save |
| AI | Agent profiles `write` (default), `ask`, `plan`; edit predictions set to subtle and hidden by default |
| Terminal allow-list | `cargo build`, `cargo test`, `cargo check` run without prompting |
| TypeScript | `vtsls` updates imports automatically when files move |
| Privacy | Telemetry (diagnostics + metrics) off |

`keymap.json` and `tasks.json` are essentially still the stock examples.

## 🌿 Version control

| Tool | Config | Notes |
|---|---|---|
| [`jj`](https://docs.jj-vcs.dev) (alias `j`) | `.config/jj/config.toml` | Commits signed with GPG (`behavior = "own"`), default command is `log` |
| `git` | `.config/git/` | Classic git alongside jj |
| `gh` | `.config/gh/` | GitHub CLI |

## 🧪 Other tools

| Tool | Config | What to remember |
|---|---|---|
| `herdr` | `.config/herdr/config.toml` | Onboarding is off; the agent panel sorts by "spaces" |
| `secretspec` | `.config/secretspec/config.toml` | Provider `keyring`, profile `development` |
| `clonee` | `.config/clonee/config.toml` | One GitHub provider labelled "Github (Personal)" |
| `btop` | `.config/btop/` | Resource monitor settings |
| Raycast | `.config/raycast/` | **Git-ignored** |
