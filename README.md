# my setup

Nothing fancy just some dev tools i like to use

## Homebrew

- `Brewfile`: tracked Homebrew taps, formulae, and casks.
- Restore on a new machine: `./install.sh` (installs Homebrew if missing, then runs `brew bundle --file=Brewfile`)
- `sync-brew.sh`: dumps the current Homebrew setup to `Brewfile`, commits any changes under `nabeelzewail@gmail.com`, and pushes to `origin` (automatically triggered via `~/Library/LaunchAgents/com.nzewail.brewfile-sync.plist`).

## Ghostty

- `ghostty/config`: Ghostty terminal configuration, linked to `~/Library/Application Support/com.mitchellh.ghostty/config` by `./install.sh`.
