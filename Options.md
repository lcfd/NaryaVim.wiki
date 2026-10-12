Some settings depend on your machine, like where your notes live. They go in an **optional** file that git ignores:

```
~/.config/nvim/lua/options.lua
```

NaryaVim works without it. When the file is missing, every feature falls back to a sensible default.

## Obsidian workspaces

`OBSIDIAN_WORKSPACES` is the list of vaults [obsidian.nvim](https://github.com/obsidian-nvim/obsidian.nvim) knows about. Without it, the folder of the current file is used as the workspace.

## Full example

```lua
local obsidian_workspaces = {
  {
    name = "personal",
    path = "~/notes/personal",
  },
  {
    name = "work",
    path = "~/notes/work",
  },
}

local M = {
  OBSIDIAN_WORKSPACES = obsidian_workspaces,
}

return M
```

## Changing everything else

Everything else is plain Lua, and you're encouraged to edit it:

| To change… | Edit |
| --- | --- |
| Editor options | `lua/config/options.lua` |
| Global keymaps | `lua/config/keymaps.lua` |
| User commands | `lua/config/commands.lua` |
| A plugin | its file in `lua/plugins/` |
| Add a plugin | create a new file in `lua/plugins/`; lazy.nvim imports it automatically |
| Remove a plugin | delete its spec (or set `enabled = false`) |
