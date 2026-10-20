# 🐟 Shell & Aliases

← [Home](Home)

Shell: [fish](https://fishshell.com) (set as the login shell via Nix). Config lives in `.config/fish/`:

```text
.config/fish/
├── config.fish        # init, aliases, env vars, PATH
├── conf.d/rustup.fish # sources ~/.cargo/env.fish
└── functions/         # one function per file (see caveats below)
```

## 🚀 What starts with every interactive shell

| Thing | Why |
|---|---|
| `devenv hook` | Auto-activates `devenv` environments when you `cd` into a project |
| `starship init` | The prompt |
| `zoxide init` | Enables `z` for jumping to frequent directories |
| `doppler`, `tailscale`, `herdr` completions | Tab-completion for those CLIs |
| `pay-respects fish --alias` | Adds the command-correction alias (I believe `f` by default ❓) |

The greeting is disabled (`fish_greeting` is empty).

## 🔤 Aliases

### Nix & system

| Alias | Expands to | Use it to… |
|---|---|---|
| `nrs` | `sudo darwin-rebuild switch --flake ~/Dotfiles/.config/nix#MacBook-Pro` | Apply the system config |
| `update` | `nix flake update --flake ~/Dotfiles/.config/nix` | Bump flake inputs |
| `upgrade` | `update && nrs` | Update, then apply |
| `check` | `nix flake check ~/Dotfiles/.config/nix` | Validate the flake |
| `clean` | `sudo nix-collect-garbage -d` | Delete old generations and free disk |
| `nixos-rebuild` *(abbr)* | `nix run nixpkgs#nixos-rebuild --` | Run `nixos-rebuild` without installing it |

### Replacements for built-ins

| Alias | Runs | Original still available as |
|---|---|---|
| `cat` | `bat` | `ocat` (`/bin/cat`) |
| `ls` | `eza --icons always` | `ols` (`/bin/ls`) |

### Single-letter shortcuts

| Alias | Command |
|---|---|
| `v` | `nvim` |
| `y` | `yazi` |
| `k` | `kubectl` |
| `j` | `jj` |
| `aria` | `aria2c` |
| `kubectx` | `kubectl config use-context` (you must pass the context name) |

## 🧰 Functions

Files in `.config/fish/functions/`:

| Function | File | What it does |
|---|---|---|
| `try <pkg…>` | `try.fish` | Opens a temporary `nix shell` with those nixpkgs packages |
| `copy <file>` | `copy.fish` | Copies a file's contents to the clipboard (`pbcopy`) |
| `clone-starter <name>` | `clone-starter.fish` | Clones the turborepo starter project and removes its git history |
| `genpasswd` | `genpasswd.fish` | Prompts for a password, hashes it with Argon2 using a fresh random salt, copies the result |
| `wipedns` | `wipedns.fish` | Flushes the macOS DNS cache |
| `getip` | `getip.fish` | Prints the local IP on `en0` |
| `generateSecret` | `generateSecret.fish` | Copies a random 32-byte base64 secret to the clipboard |

> 💡 **Keep filenames in sync.** Fish only autoloads a function from a file with the *same name*, so `functions/<name>.fish` must contain `function <name>`.

## 🌍 Environment & PATH

| Setting | Value | Purpose |
|---|---|---|
| `EDITOR` | `nvim` | Default editor |
| `TERM` | `xterm-256color` | Colour support over SSH |
| `GPG_TTY` | `(tty)` | Lets GPG prompt for passphrases in the terminal |
| `SSH_AUTH_SOCK` | `~/.bitwarden-ssh-agent.sock` | SSH keys come from the Bitwarden agent (path is hard-coded to `/Users/Maaz`) |
| `BUN_INSTALL` | `~/.bun` | Bun's home |
| `HOMEBREW_NO_ENV_HINTS` | `1` | Silences Homebrew hints (also set via Nix) |

**Added to `PATH`:** `~/.bun/bin`, `~/.local/bin`, rustup's bin (`brew --prefix rustup`), `~/.cargo/bin`, `/opt/homebrew/bin`, and Xcode's LLDB resources (for debugging servers).

Homebrew's own environment is loaded with `brew shellenv fish`.

## 🧠 Quick memory aids

- **Rebuild fast:** `nrs`. **Everything:** `upgrade`.
- **Try before installing:** `try ripgrep fd`.
- **Real `cat` / `ls`:** `ocat` / `ols`.
- **Rust:** the `rustup` package comes from Nix, but toolchains are managed by rustup itself.
