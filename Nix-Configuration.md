# ❄️ Nix Configuration

← [Home](Home)

The system is one flake that builds a single [nix-darwin](https://github.com/nix-darwin/nix-darwin) host: **`MacBook-Pro`** (user `Maaz`, `aarch64-darwin`).

## 🚪 Entry point: `flake.nix`

```text
.config/nix/flake.nix
```

It declares the inputs, then builds `darwinConfigurations."MacBook-Pro"` from `configuration.nix` plus [nix-homebrew](https://github.com/zhaofengli-wip/nix-homebrew).

- `username = "Maaz"` is defined **once** in a `let` block and passed to every module through `specialArgs` (so modules take `username` as an argument).
- `inputs` is also passed through `specialArgs`, which is how modules read packages from flake inputs.
- `system.configurationRevision` records the git revision of the build.

### 🔌 Flake inputs

| Input | Source | What it's for |
|---|---|---|
| `nixpkgs` | [`NixOS/nixpkgs`](https://github.com/NixOS/nixpkgs) (`nixpkgs-unstable`) | The package set |
| `nix-darwin` | [`nix-darwin/nix-darwin`](https://github.com/nix-darwin/nix-darwin) | macOS system configuration |
| `nix-homebrew` | [`zhaofengli-wip/nix-homebrew`](https://github.com/zhaofengli-wip/nix-homebrew) | Installs and manages Homebrew itself (Rosetta enabled, auto-migrate) |
| `helium` | [`schembriaiden/helium-browser-nix-flake`](https://github.com/schembriaiden/helium-browser-nix-flake) | Helium browser |
| `tableplus` | [`anaclumos/tableplus.nix`](https://github.com/anaclumos/tableplus.nix) | TablePlus database GUI |
| `silicate` | [`idle-river/silicate`](https://github.com/idle-river/silicate) | Your own app ❓ |
| `clonee` | [`idle-river/clonee`](https://github.com/idle-river/clonee) | Your own app ❓ (config in `.config/clonee/`) |
| `aegis` | [`idle-river/aegis`](https://github.com/idle-river/aegis) | Your own app ❓ |
| `opal` | [`idle-river/opal`](https://github.com/idle-river/opal) | Your own app ❓ |
| `sonara` | [`nolight132/sonora`](https://github.com/nolight132/sonora) | Note: input is named `sonara`, repo is `sonora` ❓ |

Every input uses `inputs.nixpkgs.follows = "nixpkgs"` so there's only one nixpkgs in the closure.

> ❓ = I couldn't tell what it does from the config alone — fill in a one-liner when you remember.

## 🎚️ `configuration.nix` — the control panel

Imports the modules and holds the [`macbook.development.*` toggles](Configuration-Options). This is the file you edit most.

```nix
imports = [
  ./modules/packages
  ./brew.nix
  ./modules/core
  ./modules/aerospace
  ./modules/development
];
```

## 🧱 Modules

| Module | Purpose |
|---|---|
| [`modules/core`](#-modulescore) | Nix daemon settings, GC, shell, fonts, sudo Touch ID, timezone, macOS defaults |
| `modules/packages` | System packages split by category — see [Packages](Packages) |
| `modules/development` | Language toolchains behind [`macbook.development.*`](Configuration-Options) toggles |
| `modules/aerospace` | AeroSpace tiling WM via `services.aerospace` — see [AeroSpace](AeroSpace) |
| `modules/tailscale` | `services.tailscale.enable = true` — **not imported right now** |
| `brew.nix` | Homebrew brews and casks |

### 🧰 `modules/core`

**`default.nix`**

| Setting | Value / effect |
|---|---|
| Fonts | `JetBrainsMono` Nerd Font |
| Shell | `programs.fish.enable`, and fish is `username`'s login shell |
| `nix.gc` | Automatic, **Sundays 03:15**, deletes generations **older than 7 days** |
| `nix.optimise.automatic` | Scheduled store de-duplication (replaced `auto-optimise-store`, which was reported to corrupt the store on macOS) |
| `nix.settings` | `nix-command flakes` enabled; `root` and the user are trusted users |
| `nix.nixPath` | Pinned to the flake's `nixpkgs` |
| `security.pam…sudo_local` | **Touch ID for `sudo`** (with `reattach`, so it works inside tmux) |
| `time.timeZone` | `America/Chicago` |
| `nixpkgs.config.allowUnfree` | `true` |
| `system.stateVersion` | `6` — don't change this casually |

**`system.nix`** — macOS defaults

| Area | Settings |
|---|---|
| Dock | Auto-hide with near-zero delay and animation, magnification on (size 70), genie minimize, bottom. Pinned: Apps, Ghostty, Helium, Zed |
| Finder | Column view, path bar and status bar on, no extension-change warning |
| Clock | 24-hour time |
| Trackpad | Tap to click, right click, rotate |
| Login window | Guest disabled, console access disabled |
| Calendar | Week starts Sunday |
| Screenshots | Saved to `~/Downloads/Screenshots` |

### 🍺 `brew.nix`

Homebrew is for things not in nixpkgs or that behave better as casks. Packages are listed in [Packages](Packages#-homebrew).

| Setting | Effect |
|---|---|
| `onActivation.cleanup = "zap"` | **Anything not listed here gets uninstalled** on rebuild |
| `onActivation.autoUpdate` / `upgrade` | Brew updates and upgrades every rebuild |
| `enableFishIntegration` | Brew available in fish |

> ⚠️ Because of `zap`, installing a cask by hand with `brew install --cask` will be removed on the next `nrs`. Add it to `brew.nix` instead.

## 📦 How packages are organised

Instead of one giant list, each file under `modules/packages/` declares its own `environment.systemPackages`. The module system **merges** them, so each file stays small.

| File | Holds |
|---|---|
| `cli.nix` | Shell UX and everyday CLI tools |
| `network.nix` | Networking, remote access, Tailscale |
| `security.nix` | Secrets, GPG, passwords |
| `containers.nix` | Podman, Kubernetes, VMs |
| `apps.nix` | GUI apps (also `zedCompat`, `tableplus`) |
| `flake-apps.nix` | Packages built from your own flake inputs, via a `fromInputs [ "name" ]` helper |

**Adding a package:** put it in the best-fitting file, then `nrs`. For a flake input, add the input in `flake.nix` and its name to `fromInputs` in `flake-apps.nix`.

## 🔁 Build & apply

| Goal | Command |
|---|---|
| Apply config | `nrs` |
| Dry build (no switch) | `darwin-rebuild build --flake ~/Dotfiles/.config/nix` |
| Update inputs | `update` |
| Update + apply | `upgrade` |
| Lint the flake | `check` |
| Free disk | `clean` |

## 🪤 Gotchas

- **Untracked files are invisible to flakes.** `git add` new `.nix` files before building.
- **`nil` and `nixd`** are both Nix language servers and both installed (`nil` in `cli.nix`, `nixd` in `development/basic.nix`). Neovim is configured for `nixd`.
- **Hard-coded values:** host `MacBook-Pro`, user `Maaz`, and platform `aarch64-darwin`. Changing the host name means updating the `#MacBook-Pro` part of the aliases too.
- **`tableplus`** in `apps.nix` has a fallback chain (`packages.default or defaultPackage or pkgs.tableplus`). It can likely be simplified once you check what the flake exposes: `nix flake show github:anaclumos/tableplus.nix`.
