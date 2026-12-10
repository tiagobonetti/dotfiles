# Agent Instructions for dotfiles

## Repository purpose

Personal dotfiles repo containing shell configs (zsh), editor configs (Vim, Neovim, SpaceVim, and LazyVim), application configs (OpenCode, Ghostty, LazyGit, Herdr), and installation scripts for macOS and Linux.

## Public Repository Warning

This repository is public. Never add company secrets, credentials, API keys, access tokens, private URLs, confidential code, customer data, personal data, or other sensitive information to tracked files.

Before committing, inspect new and modified files for secrets and other sensitive information. Use ignored local files such as `zsh-custom/local.zsh` for machine-specific values, but do not store company or confidential information there if it could be exposed or backed up elsewhere.

## Key structure

- **config-files/**: Symlink targets and editor/application configs, including `zshrc`, Neovim files, OpenCode configs, Ghostty, LazyGit, and Herdr
- **config-files/nvim/**: LazyVim Neovim configuration, symlinked to `~/.config/nvim`
- **cheatsheets/**: Personal usage cheatsheets for tools configured in this repo (e.g., `nvim`, `opencode`, `herdr`, `lazygit`, `ghostty`), kept for future reference
- **zsh-custom/**: Oh-My-Zsh custom plugins/configs, sourced via `ZSH_CUSTOM` in zshrc
  - `path.zsh` sets platform-specific PATH (Homebrew on macOS, .local/bin on Linux)
  - `alias.zsh` defines custom shell functions and aliases
  - `local.zsh` is gitignored for machine-specific overrides
- **scripts/**: Installation and setup scripts (platform-specific under linux/ and macos/)
- **zsh-custom/plugins/zsh-autosuggestions/**: Git submodule for the Zsh autosuggestions plugin
- **zsh-custom/themes/powerlevel10k/**: Git submodule for the Powerlevel10k theme

## Notable details

- Config files are meant to be symlinked to their user-level locations by `config-files/link-linux.py` or `config-files/link-macos.py`, not used directly
- Machine-specific configs go in `zsh-custom/local.zsh` (gitignored) for local overrides
- Theme: Powerlevel10k; username display handles both "tbonetti" and "t.bonetti" variants
- Global git config is managed in `config-files/gitconfig` (editor=`nvim`, delta pager, vimdiff merge/diff tool, aliases)
- Git submodules use `shallow = true` to reduce clone time
- OpenCode configuration is split across `config-files/opencode-config.json` and `config-files/opencode-cli.json`

## Common agent tasks and quirks

- **Editing shell functions**: Check `zsh-custom/alias.zsh` for custom functions like `nvim-cpp`, `nvim-diff`
- **Editing Neovim shell helpers**: Check `zsh-custom/alias.zsh` for `nvim-*`, `lvim`, and the `lvim-*` convenience aliases (LazyVim is the default `nvim` config)
- **Adding PATH entries**: Platform-specific setup in `zsh-custom/path.zsh` (Darwin/Linux branches)
- **Local machine overrides**: Use `zsh-custom/local.zsh` (created at runtime, not in repo)
- **Git submodule updates**: After modifying .gitmodules, run `git submodule update --init --recursive`
- **OpenCode permissions**: Configured in `config-files/opencode-config.json`

## Cheatsheets

We maintain `cheatsheets/` to capture answers to recurring usage questions, keybindings, and workflows for tools configured in this repo (`nvim`/LazyVim, `opencode`, `herdr`, `lazygit`, `ghostty`, `zsh`, etc.) for future reference.

- **Suggest capturing answers**: Whenever you answer a usage question about one of these applications, suggest adding a concise entry (or updating an existing one) in `cheatsheets/`. Wait for confirmation before editing unless the user explicitly asked to record it.
- **Keep entries practical**: Prefer short, scannable notes, shortcuts, and examples tailored to this setup rather than copying upstream documentation.
- **Evolve organization over time**: Start with a single file (`cheatsheets/README.md`) grouped by tool. As it grows, actively suggest breaking it apart into per-tool files, topic sections, or subdirectories when it improves findability.
- **Public repo hygiene**: Never include company-specific workflows, private URLs, or sensitive values in cheatsheets.

## Gotchas

- `AGENTS.md` is ignored globally via `config-files/gitignore-global`, but explicitly tracked in this repo via `!AGENTS.md` in `.gitignore`
- The `.DS_Store`, `.vscode/`, `.idea/` are ignored globally via gitignore-global
- Both `zshrc` and `zsh-custom/**` are used; don't duplicate config across them
