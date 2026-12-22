# dotfiles

Nix [home-manager](https://github.com/nix-community/home-manager) config: CLI tools, git, starship prompt (also used as the Claude Code status line), language toolchains (node, bun, python, rust, C), Terraform (pinned, see below), AWS CLI, GitHub CLI, tmux (config pulled from [iglikoxha/tmux](https://github.com/iglikoxha/tmux) as a flake input — TPM bootstraps itself on first tmux launch).

## New machine setup

### 1. Install Nix (with flakes)

```sh
curl -fsSL https://install.determinate.systems/nix | sh -s -- install
```

The [Determinate installer](https://install.determinate.systems) enables flakes out of the box. With the official installer instead, add `experimental-features = nix-command flakes` to `/etc/nix/nix.conf`.

### 2. Clone and activate

```sh
git clone https://github.com/iglikoxha/dotfiles.git ~/dotfiles
nix run github:nix-community/home-manager -- switch --flake ~/dotfiles
```

`home-manager switch` picks the `homeConfigurations` entry matching `$USER`. If this machine's username isn't in the list yet, add a line in `flake.nix` first:

```nix
homeConfigurations = {
  igli = mkHome "igli";
  ...
  newuser = mkHome "newuser";
};
```

After the first activation, home-manager is installed and the command is just:

```sh
home-manager switch --flake ~/dotfiles
```

### 3. Neovim config

Lives in its own repo: [iglikoxha/nvim](https://github.com/iglikoxha/nvim).

```sh
git clone https://github.com/iglikoxha/nvim.git ~/nvim
mkdir -p ~/.config
ln -s ~/nvim ~/.config/nvim
```

If `~/.config/nvim` already exists, move it aside first (`mv ~/.config/nvim ~/.config/nvim.bak`) — otherwise `ln -s` drops the link *inside* it.

### 4. Shell setup (`~/.bashrc`)

`.bashrc` isn't managed by home-manager; add these by hand:

```sh
# fnm (node version manager) — auto-switches node on cd via .nvmrc/.node-version
if command -v fnm >/dev/null 2>&1; then
  eval "$(fnm env --use-on-cd)"
fi

# starship prompt
if command -v starship >/dev/null 2>&1; then
  eval "$(starship init bash)"
fi
```

### 5. Claude Code

Claude Code isn't managed by Nix, so it can auto-update. Install it with the native installer:

```sh
curl -fsSL https://claude.ai/install.sh | bash
```

It installs to `~/.local/bin/claude`. If `claude` isn't found afterward, start a new login shell so `~/.profile` adds `~/.local/bin` to `PATH`.

The `claude-code` profile under `[profiles]` in `starship.toml` provides the status line, but `~/.claude/settings.json` isn't managed here. Point Claude Code at starship by adding:

```json
"statusLine": {
  "type": "command",
  "command": "starship statusline claude-code"
}
```

### 6. Install language toolchains (Python, Node, Rust)

uv downloads Pythons on demand (`uv run`/`uv sync` fetch whatever `.python-version` / `requires-python` asks for), so nothing is required up front. To pre-install one so new projects work offline:

```sh
uv python install 3.14
```

This links a versioned `python3.14` into `~/.local/bin` but leaves bare `python3` to Nix's interpreter, which Mason relies on for pip.

fnm ships without any node installed — `node` won't be on PATH until you install one and make it the default (used whenever a project has no `.nvmrc`):

```sh
fnm install 24
fnm default 24
```

rustup likewise ships without a toolchain — `cargo`/`rustc` are proxies that error until a default is set (used whenever a project has no `rust-toolchain.toml`). Add `rust-src` + `rust-analyzer` so the LSP matches the compiler (uninstall Mason's rust-analyzer in nvim if present, it shadows this one):

```sh
rustup default stable
rustup component add rust-src rust-analyzer
```

### 7. Start tmux at boot (native Linux)

A `tmux-server` systemd user service starts the tmux server, and the tmux config restores the last saved sessions when the server starts (tmux-resurrect, saved every 15 minutes by tmux-continuum). User services run under the systemd user manager (`user@<uid>.service`), which without linger only runs while you're logged in. Enable linger once per machine so the manager, and with it tmux, starts at boot and keeps running independently of your logins:

```sh
sudo loginctl enable-linger $USER
```

Without linger, tmux starts at your first login after boot instead. Either way, attach with `tmux a`.

## Terraform is pinned

Terraform comes from its own nixpkgs input in `flake.nix`, locked to a single commit. Its BUSL license is unfree, so the NixOS binary cache doesn't build it. Any nixpkgs update that changes Terraform or one of its dependencies, such as the Go toolchain, would recompile it locally, which is slow. Because the input points at a commit hash, `nix flake update` leaves it alone and everything else updates as usual.

To upgrade Terraform to whatever the rest of the flake is on:

1. Run `nix flake update`.
2. In `flake.lock`, copy the `rev` value under the `nixpkgs` node.
3. Paste it over the commit hash in the `nixpkgs-terraform` URL in `flake.nix`.
4. Run `home-manager switch --flake ~/dotfiles`. Expect Terraform to build from source once.

Check the installed version with `terraform version`.

## Not managed here

- **Nerd Font** — the starship preset needs one, set in the terminal emulator (on WSL: Windows Terminal's font setting; on native Linux install one, e.g. from [nerdfonts.com](https://www.nerdfonts.com)).
- **Docker** (native Linux) — the daemon is a system service, install the engine per the [official guide](https://docs.docker.com/engine/install/ubuntu/) and add yourself to the docker group (`sudo usermod -aG docker $USER`).
