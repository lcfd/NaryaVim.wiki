Clone the repository in the `nvim` config folder.

```shell
git clone https://github.com/lcfd/NaryaVim ~/.config/nvim
```

Make sure to update and compile the plugins.

Inside Neovim:

`:PackerSync`

Or in your shell:

`nvim +PackerSync`

Create a virtual environment for Python development:

`python3 -m venv ~/.config/nvim/venv`

Install `pynvim`

`~/.config/nvim/venv/bin/pip install pynvim`