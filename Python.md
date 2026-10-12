One of the main goals of NaryaVim is a great Python and Django experience. Everything below is installed by Mason, so you don't need to add editor tooling to your project's dependencies.

## What you get

| Tool | Role |
| --- | --- |
| [ruff](https://docs.astral.sh/ruff/) | Linting, quick fixes and formatting (`<leader>ff`) |
| [ty](https://github.com/astral-sh/ty) | Fast type checking |
| [pyright](https://github.com/microsoft/pyright) | Type checking, go-to-definition, references |
| [venv-selector](https://github.com/linux-cultist/venv-selector.nvim) | Switch the active virtual environment |
| [neotest](https://github.com/nvim-neotest/neotest) + neotest-python | Run pytest from Neovim |
| Snippets | Django, Django templates, HTMX and Django Ninja |
| Treesitter | `python`, `requirements` and `htmldjango` parsers |

## Recommended workflow

1. Create a virtual environment in your project root, ideally at `.venv` (e.g. `uv venv` or `python -m venv .venv`).
2. Install your project's dependencies into it.
3. Open Neovim from the project root. If the language servers don't pick up the right interpreter, press `<leader>vs` to select the venv (`<leader>vc` reuses the last one).

## Testing

neotest uses the pytest runner and the interpreter at `./.venv/bin/python` (relative to Neovim's working directory). Use the neotest API to run tests, for example:

```vim
:lua require("neotest").run.run()                    " nearest test
:lua require("neotest").run.run(vim.fn.expand("%"))  " current file
:lua require("neotest").summary.toggle()             " test tree
```

## Django templates

Files detected as `htmldjango` get Treesitter highlighting, Tailwind class completion, prettier formatting, and the HTML + JavaScript snippets on top of the Django template ones.
