## On macOS

```sh
# Install requirements
brew install ripgrep cmake fzf gnu-sed
```

## Linux

```sh
sudo apt install build-essential
```

## For all

In order to use treesitter you need to have available npm and pip.

```sh
# Clone the repository in the `nvim` config folder.
git clone https://github.com/lcfd/NaryaVim ~/.config/nvim
```

Open Neovim and wait for ALL plugins and derivatives to finish installing.

## pynvim (not required)

At the moment `pynvim` isn't used but it's good to know how to install it.

```sh
# Create a virtual environment for Python development:
python3 -m venv ~/.config/nvim/venv

# Install `pynvim`
~/.config/nvim/venv/bin/pip install pynvim
```
