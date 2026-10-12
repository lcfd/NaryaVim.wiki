## Fonts

Use a [Nerd Font](https://www.nerdfonts.com/font-downloads) to see the icons for files, languages, git and diagnostics. JetBrainsMono Nerd Font is a great default.

## Terminal

- Use a terminal with **true color** support. The theme relies on it.
- For MPD cover art, use a terminal that supports the kitty graphics protocol, like [Ghostty](https://ghostty.org/) or [kitty](https://sw.kovidgoyal.net/kitty/).
- NaryaVim also works in [Neovide](https://neovide.dev/).

## Getting around

- Lost? Press `<Space>` and wait for which-key, or open the shortcut list on the [[Keystrokes]] page.
- `<leader>fr` brings back the last picker you closed, with your query intact.
- Pin the 3–4 files you're working on with Harpoon (`-`), then jump between them with `<leader>1`…`4`. They also show in the statusline.
- `;` opens the command line without Shift.

## Health and maintenance

- `:checkhealth` reports missing tools.
- `:Lazy` manages plugins, `:Mason` manages language servers and formatters, and `:ConformInfo` shows which formatter a buffer uses.
- Big files are detected automatically, and the heavy features are turned off for them.

## Zettelkasten

Use obsidian.nvim to manage your Zettelkasten, and `:Graph` to explore it. See [[Markdown]].
