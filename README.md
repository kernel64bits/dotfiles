# dotfiles

Personal dotfiles managed with [chezmoi](https://www.chezmoi.io/).

## What's managed

| File in repo | Deployed to | Description |
|---|---|---|
| `Brewfile` | `~/Brewfile` | Homebrew packages, casks, and Mac App Store apps |
| `dot_config/starship.toml` | `~/.config/starship.toml` | Starship prompt — catppuccin mocha theme |
| `dot_config/herdr/config.toml` | `~/.config/herdr/config.toml` | herdr keybindings (prefix `ctrl+a`) |
| `dot_config/topgrade.toml` | `~/.config/topgrade.toml` | topgrade config (skips macOS system updates) |
| `dot_zshrc` | `~/.zshrc` | Zsh config |

## Bootstrap a new Mac

Clone this repo and run the bootstrap script:

```bash
git clone <repo-url> ~/LocalDocuments/dotfiles
cd ~/LocalDocuments/dotfiles
bash bootstrap.sh
```

The script will:
1. Install [Homebrew](https://brew.sh) if missing
2. Install chezmoi via brew
3. Apply all dotfiles
4. Run `brew bundle` to install all packages

## After bootstrap

## Day-to-day chezmoi usage

```bash
# After editing a file in the repo, sync to home dir
chezmoi apply

# See what's out of sync
chezmoi status

# Edit a managed file and apply in one step
chezmoi edit ~/.zshrc
```

## Tools

| Tool | Purpose |
|---|---|
| [chezmoi](https://www.chezmoi.io/) | Dotfile manager |
| [Starship](https://starship.rs) | Cross-shell prompt with catppuccin mocha theme |
| [topgrade](https://github.com/topgrade-rs/topgrade) | Upgrades everything at once (Homebrew, Mac App Store, language toolchains, …; macOS updates and containers are skipped) — run `topgrade` |
| [JetBrainsMono Nerd Font](https://www.nerdfonts.com/) | Font with icons for starship |
