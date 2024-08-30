> Be careful, those shortcuts may be outdated. I've made a lot of changes to usability lately.

The `<leader>` key is `<Space>`.

## Generic

| Keystroke    | Description                                      | Status |
| ------------ | ------------------------------------------------ | :----: |
| `jj`         | Instert Mode -> Normal Mode                      |   ✅   |
| `<C-j>`      | Save current buffer                              |   ✅   |
| `H`          | Go to the start of the line (^)                  |   ✅   |
| `L`          | Go to the end of the line ($)                    |   ✅   |
| `<leader>1`  | Toggles the current line using linewise comment  |   ✅   |
| `<leader>2`  | Toggles the current line using blockwise comment |   🤷   |
| `xx`         | Close the current buffer                         |   ✅   |
| `xa`         | Close all buffer apart the current one           |   ✅   |
| `m`          | Go to the next buffer                            |   ✅   |
| `M`          | Go to the previous buffer                        |   ✅   |
| `<leader>gg` | Open the Git panel (Neogit)                      |   ✅   |
| `<leader>ff` | Format the current buffer                        |   ✅   |

## Telescope

### Files

| Keystroke         | Description                                                                       | Status |
| ----------------- | --------------------------------------------------------------------------------- | :----: |
| `<leader><space>` | Lists files in your current working directory, respects .gitignore (find_files)   |   ✅   |
| `<leader>fo`      | Lists previously open files (oldfiles)                                            |   ✅   |
| `<leader>fi`      | Live fuzzy search inside of the currently open buffer (current_buffer_fuzzy_find) |   ✅   |
| `<leader>fb`      | Lists open buffers in current Neovim instance (buffers)                           |   ✅   |

### Atomic search

| Keystroke    | Description                                                                                                             | Status |
| ------------ | ----------------------------------------------------------------------------------------------------------------------- | :----: |
| `<leader>fh` | Lists available help tags and opens a new window with the relevant help info on <CR> (help_tags)                        |   ✅   |
| `<leader>s`  | Search selected text with grep. `y<ESC>:Telescope live_grep default_text=<c-r>0<CR>`                                    |   ✅   |
| `<leader>fw` | Search for a string in your current working directory and get results live as you type, respects .gitignore (live_grep) |   ✅   |
| `<leader>fg` | Searches for the string under your cursor in your current working directory (grep_string).                              |   ✅   |

### Projects

| Keystroke    | Description                                                                           | Status |
| ------------ | ------------------------------------------------------------------------------------- | :----: |
| `<leader>pp` | Open projects lists                                                                   |   ✅   |
| `<C-a>`      | While list is open: Save the current folder in the list.                              |   ✅   |
| `<C-l>`      | While list is open: Set the current work directory of Neovim to the selected project. |   ✅   |

### Git

| Keystroke    | Description                                                     | Status |
| ------------ | --------------------------------------------------------------- | :----: |
| `<leader>gb` | Lists all branches                                              |   ✅   |
| `<leader>gc` | Lists git commits with diff preview, checkout action            |   ✅   |
| `<leader>gs` | Lists current changes per file with diff preview and add action |   ✅   |

## LSP

| Keystroke    | Description                                 | Status |
| ------------ | ------------------------------------------- | :----: |
| `<leader>rn` | Rename what's under the cursor              |   ✅   |
| `<leader>lr` | Rename what's under the cursor              |   ✅   |
| `<leader>ca` | Trigger code action                         |   ✅   |
| `gd`         | Go to definition                            |   ✅   |
| `gi`         | Go to implementation                        |   ✅   |
| `gr`         | Go to references                            |   ✅   |
| `<leader>ds` | Show document symbols                       |   ✅   |
| `<leader>ws` | Show workspace symbols                      |   ✅   |
| `K`          | Show hover documentation (Markdown preview) |   ✅   |
| `<C-k>`      | Show signature documentation                |   ✅   |
| `gD`         | Go to declaration                           |   ✅   |
| `<leader>D`  | Show type definition                        |   ✅   |
| `<C-a>`      | Trigger autocomplete                        |   ✅   |

## Diagnostic

| Keystroke    | Description                                                                                        | Status |
| ------------ | -------------------------------------------------------------------------------------------------- | :----: |
| `<leader>lk` | Lists Diagnostics for all open buffers or a specific buffer. Use option bufnr=0 for current buffer |   ✅   |
| `<leader>lj` | Diagnostic of element in hover                                                                     |   ✅   |
| `[d`         | Go to previous error                                                                               |   ✅   |
| `]d`         | Go to next error                                                                                   |   ✅   |

## neo-tree

| Keystroke | Description          | Status |
| --------- | -------------------- | :----: |
| `\`       | Toggle the tree view |   ✅   |

## Git (Neogit)

| Keystroke    | Description        | Status |
| ------------ | ------------------ | :----: |
| `<leader>gg` | Open the Git panel |   ✅   |

## Zen mode

| Keystroke    | Description      | Status |
| ------------ | ---------------- | :----: |
| `<leader>zz` | Trigger zen mode |   ✅   |

## Legend

| Symbol | Description |
| :----: | ----------- |
|   ✅   | Comfortable |
|   🤷   | Not sure    |
|   🕵️   | To change   |
