You have to create a new file: `/.config/nvim/config.lua`.
This file is Git ignored and have must return specific content.

Here a [full example](Full-example-of-config).

## Obsidian
`OBSIDIAN_WORKSPACES` is the main reason the config file exists.
They aren't mandatory but configuring specific folders improve significantly the workflow.

## Full example of config
```lua
local obsidian_workspaces = {
  {
    name = "example1",
    path = "~/my-workspace1",
  },
  {
    name = "example2",
    path = "~/my-workspace2",
  },
}

local M = {
  OBSIDIAN_WORKSPACES = obsidian_workspaces
}

return M
```