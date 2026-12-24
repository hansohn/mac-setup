<div align="center">
  <h1>mac-setup</h1>
  <p>Opinionated macOS setup for infrastructure and platform engineering.</p>
  <p>
    <!-- CI -->
    <a href="https://github.com/hansohn/mac-setup/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/hansohn/mac-setup/ci.yml?branch=main&label=CI&style=for-the-badge"></a>
    <!-- Tag -->
    <a href="https://github.com/hansohn/mac-setup/tags"><img alt="Tag" src="https://img.shields.io/github/v/tag/hansohn/mac-setup?sort=semver&style=for-the-badge"></a>
    <!-- License -->
    <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/hansohn/mac-setup?style=for-the-badge"></a>
  </p>
  <p>
    <a href="#prerequisites">Prerequisites</a> •
    <a href="#installation">Installation</a> •
    <a href="#whats-included">What's Included</a> •
    <a href="#configuration">Configuration</a> •
    <a href="#development">Development</a> •
    <a href="#contributing">Contributing</a>
  </p>
</div>

## Overview

Sets up a macOS machine for infrastructure and platform work: the Terraform, Ansible, Kubernetes and AWS toolchains, plus the shell, editor and terminal configuration the author uses daily. It is a work in progress, updated as the tools and preferences change.

## Highlights

- **One declarative package list** // Formulae, casks, Mac App Store apps and taps live in the [`Brewfile`](Brewfile), installed with a single `brew bundle install`
- **Profiles** // Optional `work` and `personal` overlays, plus a gitignored `Brewfile.local` for one machine
- **Idempotent** // `install.sh` is safe to re-run; every step is guarded
- **Dotfiles and Neovim as their own repos** // Cloned and linked, not vendored, so they update independently
- **Drift detection** // `make brew/drift` lists what is installed but not declared

## Prerequisites

- macOS with **Administrator permissions**. The run uses `sudo` throughout.
- Signed in to the **App Store**. The four `mas` entries in the Brewfile fail otherwise, and `mas signin` has not worked since macOS 10.13.
- Optional: set `ROSETTA_ENABLED="true"` in `config.sh` to install Rosetta 2. No cask needs it. It only speeds up `linux/amd64` containers in Docker Desktop (*"Use Rosetta for x86/amd64 emulation"*) on Apple Silicon.

[`preflight.sh`](preflight.sh) handles the rest. The installer sources it, so there is nothing to run by hand. It installs the [Command line Tools for Xcode](https://developer.apple.com/xcode/) if they are absent, and it caches `sudo` for the whole run.

## Installation

> [!WARNING]
> The installer replaces your shell and editor configuration. Existing files at those paths are **moved**, not merged, to a dated backup directory. Paths that are already symlinks are left alone. See [Dotfiles](#dotfiles).

```bash
# clone the repo
git clone https://github.com/hansohn/mac-setup.git
cd mac-setup

# create your config. config.sh is gitignored, so the repo never carries a
# real name or address. the installer refuses to run without it.
cp config.sh.example config.sh && vi config.sh

# run the installer
./install.sh
```

`install.sh` is safe to re-run. Every step is guarded, so a second run updates an existing machine instead of reinstalling it.

## What's Included

Everything installable is declared in the [`Brewfile`](Brewfile). This is a summary by area, not an inventory.

### Command line

| Area | Tools |
|---|---|
| Cloud & Kubernetes | `awscli`, `aws-vault`, `gcloud-cli`, `helm`, `k9s`, `kind`, `kubernetes-cli`, `kubectx`, `kustomize`, `argocd`, `cfn-lint`, `session-manager-plugin` |
| Infrastructure as code | `terraform`, `terragrunt`, `terraform-docs`, `terraform-ls`, `tflint`, `tfsec`, `packer`, `vagrant`, `ansible`, `ansible-lint` |
| Shell & editors | `zsh` with oh-my-zsh, `bash`, `neovim`, `macvim`, `tmux`, `git`, `lazygit`, `gh`, `tree-sitter` |
| Search & files | `fzf`, `ripgrep`, `fd`, `bat`, `tree`, `grep`, `jq`, `curl`, `wget`, `1password-cli` |
| Languages | `go`, `lua`, `maven`, `pyenv`, `nvm`, `uv`; Rust via `rustup`, installed by [`apps/rust.sh`](apps/rust.sh) |
| Linting | `shellcheck`, `yamllint`, `jsonlint`, `golangci-lint`, `selene` |

### AI

`opencode`, `ollama` and `claude` (Claude Code) on the command line, plus the ChatGPT desktop app.

### Applications

1Password, Adobe Acrobat Reader, AppCleaner, Discord, Docker Desktop, Firefox, Ghostty, Google Chrome, Google Drive, iTerm2, Microsoft Teams, Obsidian, Postman, Raycast, Rectangle, Signal, Slack, Spotify, VirtualBox, Visual Studio Code, Wireshark and Zoom, plus the Hack Nerd Font and the Zulu 21 JDK.

From the Mac App Store: Amphetamine, Decompressor, iMazing HEIC Converter and Kindle.

### Configured, not installed

The scripts in [`apps/`](apps) install nothing. They run after `brew bundle` and only configure: `git` identity and defaults, `bash`, `zsh` with oh-my-zsh, `vim` with vim-plug and its plugins, Rust via `rustup`, iTerm2 shell integration and colour schemes, the macOS Terminal colorscheme, and vagrant plugins.

Two exceptions:

- [`apps/homebrew.sh`](apps/homebrew.sh) installs Homebrew itself, the one thing a Brewfile cannot install.
- [`apps/nvim.sh`](apps/nvim.sh) clones [hansohn/nvim](https://github.com/hansohn/nvim) to `~/.config/nvim`. The Neovim config is its own repo, so it updates without a change here.

macOS defaults (Dock, Finder, screenshots, firewall, timezone) are applied from [`customizations/`](customizations).

### Color palettes

- [solarized](https://ethanschoonover.com/solarized/)
- [tokyonight](https://github.com/folke/tokyonight.nvim)

## Configuration

Settings live in `config.sh`, copied from [`config.sh.example`](config.sh.example).

### Profiles

The base [`Brewfile`](Brewfile) is what every machine gets. Optional overlays install on top of it:

| File | Tracked | Applies to |
|---|---|---|
| `Brewfile.work` | yes | every machine the employer owns |
| `Brewfile.personal` | yes | every machine you own |
| `Brewfile.local` | **no** | this one machine |

- Set `PROFILE="work"` or `PROFILE="personal"` in `config.sh` to select an overlay.
- `Brewfile.local` needs no setting. It is applied last whenever it exists, so a one-off always wins.
- Profile files are tracked so a replacement laptop reproduces from the repo, not from memory.

To choose between them, ask: *if this laptop died tomorrow, would I want this on the replacement?* Yes means a profile. No means `Brewfile.local`.

The base list stays broad. Only items that are unwelcome on an employer-managed machine, or that serve a personal account, are split out. `Brewfile.personal` holds `doctl`, `packer`, the Tor Browser, the UniFi controller, Discord, Signal and Kindle.

### Keeping the Brewfile honest

```sh
make brew/check     # declared but missing or outdated
make brew/drift     # installed but NOT declared
make brew/dump      # regenerate the Brewfile from this machine
```

Run `make brew/drift` periodically. It answers "what did I install months ago and never write down?"

### Naming conventions

Settings in `config.sh` follow four rules, so a new one has an obvious name:

| Rule | |
|---|---|
| Case marks scope | `UPPER_SNAKE` for config and constants, `lower_snake` for a script's internal working variables |
| Domain first | `<DOMAIN>_<ATTRIBUTE>`, e.g. `GIT_USER_NAME`, `GIT_USER_EMAIL`. Group by subject, not by verb, so everything about one tool sorts together |
| Booleans end in `_ENABLED` | `ROSETTA_ENABLED`, `RUST_NIGHTLY_ENABLED`. Read through `is_enabled()` in [`lib.sh`](lib.sh), which accepts `true`/`yes`/`on`/`1` in any case |
| Paths carry a type suffix | `_DIR` for a directory, `_FILE` for one file, `_PATH` for a colon-separated list. No abbreviations — `_LOC` is ambiguous |

One exception: a variable another tool defines keeps that tool's name. `SHOW_AWS_PROMPT` and `DEFAULT_USER` are read by oh-my-zsh, so renaming them to fit the table would silently disable what they control.

Anything early in the run must stay **bash 3.2 compatible** — `/bin/bash` on a factory Mac is 3.2.57, and [`preflight.sh`](preflight.sh) executes before Homebrew installs bash 5. No `${var,,}`, `mapfile`, or associative arrays there.

## Dotfiles

The dotfiles are their own repo, [hansohn/dotfiles](https://github.com/hansohn/dotfiles). `apps/dotfiles.sh` clones it to `~/.dotfiles` and runs its installer, which owns the linking.

It covers:

- the shell: `~/.zshenv`, `~/.zprofile`, `~/.zshrc`
- the editor: `~/.vimrc`, `~/.vim/plugins.vim`
- git: `~/.gitconfig`, `~/.config/git/ignore`
- configs for tmux, ghostty, k9s, bat, gh, ssh, terraform and more

`--bootstrap` is passed, so it also fetches what those configs need to load: oh-my-zsh, `zsh-autosuggestions`, `zsh-syntax-highlighting`, vim-plug and the vim plugins.

The Neovim config is separate: [hansohn/nvim](https://github.com/hansohn/nvim), cloned to `~/.config/nvim` by `apps/nvim.sh`.

## Development

```bash
make help       # list targets
make lint       # run shellcheck, yamllint, actionlint and zizmor
make test       # run tests
make validate   # parse the Brewfile (macOS, needs Homebrew)
```

Lint tools needed locally: [shellcheck](https://www.shellcheck.net/), [yamllint](https://yamllint.readthedocs.io/),
[actionlint](https://github.com/rhysd/actionlint) and [zizmor](https://docs.zizmor.sh/).

> [!TIP]
> Add a `## Help text` comment above a target to list it in `make help`.

## Security

To report a vulnerability, see the [Security Policy](https://github.com/hansohn/.github/blob/HEAD/SECURITY.md).
Do not open a public issue.

## Contributing

Contributions are welcome. See the [Contributing Guide](https://github.com/hansohn/.github/blob/HEAD/CONTRIBUTING.md)
for the full workflow.

- Report bugs via [Bug Reports](https://github.com/hansohn/mac-setup/issues/new?template=bug-report.yml)
- Request features via [Feature Requests](https://github.com/hansohn/mac-setup/issues/new?template=feature-request.yml)
- Ask for help via [Support Requests](https://github.com/hansohn/mac-setup/issues/new?template=support-request.yml)
- Follow the [Code of Conduct](https://github.com/hansohn/.github/blob/HEAD/CODE_OF_CONDUCT.md)

## License

MIT. See [LICENSE](LICENSE).
