## Requirements

| Requirement | Why |
| --- | --- |
| **Neovim ≥ 0.11** | Native LSP config API and nvim-treesitter `main` |
| `git`, a C compiler, `make` | Plugin installation, Treesitter parsers, LuaSnip regex support |
| `node` + `npm` | Most language servers and prettier, installed by Mason |
| `python3` | Python language servers installed by Mason |
| `ripgrep` | Live grep and `:grep` |
| A [Nerd Font](https://www.nerdfonts.com/) | Icons |
| _Optional:_ `lazygit`, `gh` | Git UI and the GitHub issues/PRs on the dashboard |
| _Optional:_ MPD, ImageMagick | Music player and cover art (see [[Extras]]) |

### macOS

```sh
brew install neovim git ripgrep node python lazygit gh
xcode-select --install   # C compiler and make
```

### Debian / Ubuntu

```sh
sudo apt install build-essential git ripgrep nodejs npm python3 python3-venv
```

The Neovim package in many distributions is older than 0.11. Use the [official release](https://github.com/neovim/neovim/releases) or the AppImage if `nvim --version` shows an older version.

## Install

```sh
# 1. Back up your current config (if you have one)
mv ~/.config/nvim ~/.config/nvim.bak
mv ~/.local/share/nvim ~/.local/share/nvim.bak

# 2. Clone NaryaVim
git clone https://github.com/lcfd/NaryaVim ~/.config/nvim

# 3. Start Neovim
nvim
```

On first start:

1. **lazy.nvim** bootstraps itself and installs every plugin (`:Lazy`).
2. **Mason** installs the language servers, the formatters (stylua, prettier) and the `tree-sitter` CLI (`:Mason`). Each server attaches to your open buffers as soon as its install finishes.
3. **nvim-treesitter** compiles the parsers once the `tree-sitter` CLI is available.

Wait for all three to finish, restart Neovim, then run `:checkhealth` to spot anything missing.

## Tree-sitter CLI

Parsers on nvim-treesitter's `main` branch are built with the `tree-sitter` **CLI**. Mason installs it for you. If you'd rather use a system copy, make sure the CLI (not just `libtree-sitter`) is on your `$PATH`:

```sh
brew install tree-sitter-cli   # macOS: the plain `tree-sitter` formula is only the library
npm install -g tree-sitter-cli # anywhere with npm
```

## Updating

```sh
cd ~/.config/nvim && git pull
```

Then run `:Lazy sync` to update plugins and `:MasonUpdate` to update the tooling.
