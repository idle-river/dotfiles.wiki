# 📦 Packages

← [Home](Home)

What's installed and what each thing is *for*. Grouped the same way as the files in `modules/packages/`.

> ❓ = description not verified from the config — worth a quick check next time you touch it.
> Package names link to [search.nixos.org](https://search.nixos.org/packages) so you can look up the real description and version.

**Jump to:** [CLI](#-cli) · [Network](#-network) · [Security](#-security) · [Containers & VMs](#-containers--vms) · [Apps](#-apps) · [Flake apps](#-flake-apps) · [Development](#-development) · [Homebrew](#-homebrew)

---

## 🧰 CLI
`modules/packages/cli.nix`

| Package | What it does |
|---|---|
| [`bat`](https://search.nixos.org/packages?query=bat) | `cat` with syntax highlighting — aliased to `cat` |
| [`btop`](https://search.nixos.org/packages?query=btop) | Resource monitor ("Activity Monitor in the terminal") |
| [`carapace`](https://search.nixos.org/packages?query=carapace) | Multi-shell completion engine |
| [`cmatrix`](https://search.nixos.org/packages?query=cmatrix) | Matrix-style falling-text animation |
| [`eza`](https://search.nixos.org/packages?query=eza) | Modern `ls` with icons — aliased to `ls` |
| [`fastfetch`](https://search.nixos.org/packages?query=fastfetch) | System info summary |
| [`ffmpeg`](https://search.nixos.org/packages?query=ffmpeg) | Audio/video conversion |
| [`fzf`](https://search.nixos.org/packages?query=fzf) | Fuzzy finder |
| [`nil`](https://search.nixos.org/packages?query=nil) | Nix language server (`nixd` is also installed) |
| [`parallel`](https://search.nixos.org/packages?query=parallel) | GNU parallel — run commands concurrently |
| [`pay-respects`](https://search.nixos.org/packages?query=pay-respects) | Fixes your last mistyped command (a `thefuck` replacement) |
| [`rar`](https://search.nixos.org/packages?query=rar) | RAR archives |
| [`ripgrep`](https://search.nixos.org/packages?query=ripgrep) | Fast code/text search (`rg`) |
| [`sqlite`](https://search.nixos.org/packages?query=sqlite) | Embedded SQL database + CLI |
| [`starship`](https://search.nixos.org/packages?query=starship) | Shell prompt |
| [`stow`](https://search.nixos.org/packages?query=stow) | Symlink manager — links this repo into `~` |
| [`unzip`](https://search.nixos.org/packages?query=unzip) | ZIP extraction |
| [`xz`](https://search.nixos.org/packages?query=xz) | `.xz` compression |
| [`yazi`](https://search.nixos.org/packages?query=yazi) | Terminal file manager — alias `y` |
| [`yt-dlp`](https://search.nixos.org/packages?query=yt-dlp) | Download video/audio from many sites |
| [`zoxide`](https://search.nixos.org/packages?query=zoxide) | Smarter `cd` that learns your frequent directories |

## 🌐 Network
`modules/packages/network.nix`

| Package | What it does |
|---|---|
| [`aria2`](https://search.nixos.org/packages?query=aria2) | Multi-connection downloader — alias `aria` → `aria2c` |
| [`caddy`](https://search.nixos.org/packages?query=caddy) | Web server / reverse proxy |
| [`doggo`](https://search.nixos.org/packages?query=doggo) | Friendly DNS lookup client |
| [`fast`](https://search.nixos.org/packages?query=fast) | ❓ Internet speed test CLI (probably fast.com) |
| [`mosh`](https://search.nixos.org/packages?query=mosh) | SSH-like shell that survives roaming and sleep |
| [`openssh`](https://search.nixos.org/packages?query=openssh) | Nix-provided SSH client/server tools |
| [`tailscale`](https://search.nixos.org/packages?query=tailscale) | Tailscale VPN CLI |
| [`tailscale-gui`](https://search.nixos.org/packages?query=tailscale-gui) | Tailscale menu-bar app |
| [`wakeonlan`](https://search.nixos.org/packages?query=wakeonlan) | Send Wake-on-LAN packets |
| [`wget`](https://search.nixos.org/packages?query=wget) | File downloader |
| [`wireshark`](https://search.nixos.org/packages?query=wireshark) | Packet capture and analysis |
| [`xh`](https://search.nixos.org/packages?query=xh) | Friendly HTTP client (curl/httpie alternative) |

> ℹ️ The Tailscale **daemon** isn't enabled via Nix — `modules/tailscale/` exists but isn't imported. Only the CLI and GUI packages are installed.

## 🔐 Security
`modules/packages/security.nix`

| Package | What it does |
|---|---|
| [`bitwarden-cli`](https://search.nixos.org/packages?query=bitwarden-cli) | Bitwarden from the terminal (`bw`) |
| [`doppler`](https://search.nixos.org/packages?query=doppler) | Doppler secrets manager CLI (fish completions loaded) |
| [`gnupg`](https://search.nixos.org/packages?query=gnupg) | GPG — also used for `jj` commit signing |
| [`openssl`](https://search.nixos.org/packages?query=openssl) | Crypto toolkit (`openssl rand -base64 32` etc.) |
| [`pass`](https://search.nixos.org/packages?query=pass) | GPG-based password store |
| [`secretspec`](https://search.nixos.org/packages?query=secretspec) | Declarative secrets for projects — uses the macOS keyring, `development` profile |

## 🐳 Containers & VMs
`modules/packages/containers.nix`

| Package | What it does |
|---|---|
| [`podman`](https://search.nixos.org/packages?query=podman) | Daemonless container engine |
| [`podman-compose`](https://search.nixos.org/packages?query=podman-compose) | Compose files for Podman |
| [`podman-desktop`](https://search.nixos.org/packages?query=podman-desktop) | Podman GUI |
| [`podman-tui`](https://search.nixos.org/packages?query=podman-tui) | Podman terminal UI |
| [`kubectl`](https://search.nixos.org/packages?query=kubectl) | Kubernetes CLI — alias `k` |
| [`kubernetes-helm`](https://search.nixos.org/packages?query=kubernetes-helm) | Helm charts |
| [`helmfile`](https://search.nixos.org/packages?query=helmfile) | Declarative Helm releases |
| [`minikube`](https://search.nixos.org/packages?query=minikube) | Local Kubernetes cluster |
| [`lima`](https://search.nixos.org/packages?query=lima) | Lightweight Linux VMs |
| [`qemu`](https://search.nixos.org/packages?query=qemu) | Emulation / virtualization |
| [`utm`](https://search.nixos.org/packages?query=utm) | macOS VM app |

## 🧩 Apps
`modules/packages/apps.nix`

| Package | What it does |
|---|---|
| [`aldente`](https://search.nixos.org/packages?query=aldente) | Battery charge limiter |
| [`appcleaner`](https://search.nixos.org/packages?query=appcleaner) | Uninstall apps along with leftover files |
| [`bitwarden-desktop`](https://search.nixos.org/packages?query=bitwarden-desktop) | Bitwarden app (also the SSH agent socket used in `config.fish`) |
| [`bruno`](https://search.nixos.org/packages?query=bruno) | API client (Postman alternative) |
| [`element-desktop`](https://search.nixos.org/packages?query=element-desktop) | Matrix chat client |
| [`herdr`](https://search.nixos.org/packages?query=herdr) | ❓ Terminal tool with an "agent panel" and "spaces" (fish completions loaded) |
| [`iina`](https://search.nixos.org/packages?query=iina) | Media player |
| [`localsend`](https://search.nixos.org/packages?query=localsend) | Send files across the local network |
| [`moonlight`](https://search.nixos.org/packages?query=moonlight) | Game-streaming client |
| [`raycast`](https://search.nixos.org/packages?query=raycast) | Launcher (its config folder is git-ignored) |
| [`slack`](https://search.nixos.org/packages?query=slack) | Team chat |
| `tableplus` | Database GUI — built from the `tableplus` flake input |
| [`vesktop`](https://search.nixos.org/packages?query=vesktop) | Discord client |
| [`whatcable`](https://search.nixos.org/packages?query=whatcable) | ❓ Utility app for identifying a connected cable's capabilities |
| [`zed-editor`](https://search.nixos.org/packages?query=zed-editor) | Zed editor (installs the command as `zeditor`) |
| `zedCompat` | Tiny shim that adds a `zed` command pointing at `zeditor` |

## ❄️ Flake apps
`modules/packages/flake-apps.nix` — built from your own flake inputs.

| App | Source | Notes |
|---|---|---|
| `helium` | [schembriaiden/helium-browser-nix-flake](https://github.com/schembriaiden/helium-browser-nix-flake) | Helium browser — pinned in the Dock |
| `clonee` | [idle-river/clonee](https://github.com/idle-river/clonee) | ❓ Has a config with a personal GitHub provider |
| `silicate` | [idle-river/silicate](https://github.com/idle-river/silicate) | ❓ |
| `aegis` | [idle-river/aegis](https://github.com/idle-river/aegis) | ❓ |
| `opal` | [idle-river/opal](https://github.com/idle-river/opal) | ❓ |
| `sonara` | [nolight132/sonora](https://github.com/nolight132/sonora) | ❓ |

## 🛠️ Development
Behind the [`macbook.development.*`](Configuration-Options) toggles.

| Group | Packages | Why |
|---|---|---|
| **base** (`enable`) | `devenv`, `fd`, `gh`, `jujutsu`, `neovim`, `nixd`, `nixfmt`, `nixfmt-tree`, `opencode`, `tmux` | `devenv` auto-activates per-directory environments; `gh` is the GitHub CLI; `jujutsu` is `jj`; `nixd` + `nixfmt` are the Nix LSP and formatter; `opencode` is an AI coding agent in the terminal |
| **rust** | `rustup` | Toolchain manager |
| **python** | `python3`, `uv`, `ruff`, `black`, `sphinx`, `basedpyright` | `uv` = packages/venvs, `ruff` = linter, `black` = formatter, `basedpyright` = type checker/LSP |
| **go** | `go`, `gopls`, `air` | `air` live-reloads Go apps |
| **js** | `nodejs`, `bun`, `typescript` | Runtimes + the TypeScript compiler |
| **c** | `gcc`, `cmake`, `ninja`, `nasm`, `pkg-config` (+ `glfw` with `c.gui`) | C/C++ toolchain and assembler |
| **zig** (off) | `zig`, `zls`, `pkg-config` | |
| **arduino** (off) | `arduino-cli`, `arduino-language-server` | IDE is installed manually |

## 🍺 Homebrew
`brew.nix` — anything not listed here is **removed** on rebuild (`cleanup = "zap"`).

| Item | Type | What it is |
|---|---|---|
| `pinentry-mac` | brew | macOS passphrase prompt for GPG |
| `sevenzip` | brew | 7-Zip archives |
| `ghostty` | cask | Terminal emulator |
| `claude` | cask | Claude desktop app |
| `rustdesk` | cask | Remote desktop |
| `tunnelblick` | cask | OpenVPN client |
| `superwhisper` | cask | ❓ Voice dictation |
| `cotypist` | cask | ❓ Typing assistant |
