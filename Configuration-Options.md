# 🎛️ Configuration Options

← [Home](Home)

All custom options live under the **`macbook.*`** namespace. Today there is one group, **`macbook.development`**, defined in [`modules/development/options.nix`](https://github.com/pure-sagacity/dotfiles/blob/HEAD/.config/nix/modules/development/options.nix) and set in [`configuration.nix`](https://github.com/pure-sagacity/dotfiles/blob/HEAD/.config/nix/configuration.nix).

Every option is a plain on/off switch (`mkEnableOption`, type `bool`, **default `false`**).

## 🧭 Current settings

```nix
macbook.development = {
  enable = true;
  rust.enable = true;
  zig.enable = false;
  c = {
    enable = true;
    gui.enable = false;
  };
  python.enable = true;
  go.enable = true;
  js.enable = true;
  arduino.enable = false;
};
```

## 📋 Reference

| Option | Default | Now | Installs / sets | Module |
|---|:---:|:---:|---|---|
| `macbook.development.enable` | `false` | ✅ | **Master switch.** Base dev tools: `devenv`, `fd`, `gh`, `jujutsu`, `neovim`, `nixd`, `nixfmt`, `nixfmt-tree`, `opencode`, `tmux` | `basic.nix` |
| `macbook.development.rust.enable` | `false` | ✅ | `rustup`, and sets `RUST_BACKTRACE=1` | `rust.nix` |
| `macbook.development.python.enable` | `false` | ✅ | `python3`, `uv`, `ruff`, `black`, `sphinx`, `basedpyright` | `python.nix` |
| `macbook.development.go.enable` | `false` | ✅ | `go`, `gopls`, `air` | `go.nix` |
| `macbook.development.js.enable` | `false` | ✅ | `nodejs`, `bun`, `typescript` | `js.nix` |
| `macbook.development.c.enable` | `false` | ✅ | `gcc`, `cmake`, `ninja`, `nasm`, `pkg-config` | `c.nix` |
| `macbook.development.c.gui.enable` | `false` | ❌ | `glfw` (also requires `c.enable`) | `c.nix` |
| `macbook.development.zig.enable` | `false` | ❌ | `zig`, `zls`, `pkg-config` | `zig.nix` |
| `macbook.development.arduino.enable` | `false` | ❌ | `arduino-cli`, `arduino-language-server` (the IDE itself must be installed separately) | `arduino.nix` |

> 💡 **How gating works:** every language module is guarded by `cfg.enable && cfg.<lang>.enable`. Turning the master `enable` off disables **all** of them regardless of the individual switches.

### Quick recipes

| I want… | Set |
|---|---|
| A bare machine, no dev tools | `macbook.development.enable = false;` |
| Only Rust and Go | `enable = true;` + `rust.enable = true;` + `go.enable = true;`, rest `false` |
| Try Zig | `zig.enable = true;` then `nrs` |
| GLFW for C graphics work | `c.enable = true;` + `c.gui.enable = true;` |

## ➕ Adding a new option

Say you want a `macbook.containers` toggle or a new language (`foo`):

1. **Declare it** in `modules/development/options.nix` (or a new options file for a new namespace):

   ```nix
   foo.enable = mkEnableOption "Foo development tools";
   ```

2. **Write the module** `modules/development/foo.nix`, copying an existing one such as `go.nix`:

   ```nix
   { lib, pkgs, config, ... }:
   let
     cfg = config.macbook.development;
   in
   {
     config = lib.mkIf (cfg.enable && cfg.foo.enable) {
       environment.systemPackages = with pkgs; [ foo ];
     };
   }
   ```

3. **Import it** in `modules/development/default.nix`.
4. **Switch it on** in `configuration.nix`: `foo.enable = true;`
5. `git add` the new file, then `nrs`.

## 🔍 Not `macbook.*`, but worth knowing

These are standard nix-darwin / Nix options you've customised:

| Option | Where | Effect |
|---|---|---|
| `homebrew.onActivation.cleanup = "zap"` | `brew.nix` | Removes anything not declared |
| `nix.gc.*` / `nix.optimise.automatic` | `modules/core/default.nix` | Weekly GC + scheduled store de-dup |
| `system.defaults.*` | `modules/core/system.nix` | Dock, Finder, trackpad, clock… |
| `services.aerospace.settings` | `modules/aerospace/default.nix` | Window manager bindings |

See [Nix Configuration](Nix-Configuration) for the full picture.
