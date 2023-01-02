The `<leader>` key is `<Space>`.

## Generic

| Keystroke      | Description | Status |
| ----------- | ----------- | ----------- |
| `H` | Go to the start of the line (^) | ✅ |
| `L` |    Go to the end of the line ($) | ✅ |
| `<leader>1` | Toggles the current line using linewise comment | ✅ [Link](https://github.com/numToStr/Comment.nvim#-usage) | 
| `<leader>2` | Toggles the current line using blockwise comment | 🤷‍♂️ |
| `xx` | Close gracefully the current buffer | ✅ |
| `m` | Go to the next buffer | ✅ |
| `M` | Go to the previous buffer | ✅ |
| `<leader>gg` | Open the Git panel (Neogit) | ✅ |
| `ff` | Format the current buffer | ✅ |

## Telescope

### Files

| Keystroke      | Description |  Status |
| ----------- | ----------- | ----------- |
| `<leader><space>` | Files: Lists files in your current working directory, respects .gitignore (find_files) | ✅ |
| `<leader>fo` | Files: Lists previously open files (oldfiles) | ✅ |
| `<leader>fi` | Files: Live fuzzy search inside of the currently open buffer (current_buffer_fuzzy_find) | ✅ |
| `<leader>fb` | Files: Lists open buffers in current Neovim instance (buffers) | ✅ |
| `<leader>fw` | Files: Search for a string in your current working directory and get results live as you type, respects .gitignore (live_grep) | ✅ |
| `<leader>fg` | Files: Searches for the string under your cursor in your current working directory (grep_string). | ✅ |

### Atomic search

| Keystroke      | Description |  Status |
| ----------- | ----------- | ----------- |
| `<leader>fh` | Lists available help tags and opens a new window with the relevant help info on <CR> (help_tags) | ✅ |
| `<leader>s` | Search selected text with grep. `y<ESC>:Telescope live_grep default_text=<c-r>0<CR>` | ✅ |

### Git

| Keystroke      | Description |  Status |
| ----------- | ----------- | ----------- |
| `<leader>gb` | Git: Lists all branches | ✅ |
| `<leader>gc` | Git: Lists git commits with diff preview, checkout action | ✅ |
| `<leader>gs` | Git: Lists current changes per file with diff preview and add action | ✅ |


### LSP TO-FIX

| Keystroke      | Description |  Status |
| ----------- | ----------- | ----------- |
| `<leader>lo` | LSP: Lists LSP document symbols in the current buffer (lsp_document_symbols) | ✅NO |
| `<leader>lr` | LSP: Lists LSP references for the word under the cursor (lsp_references) | ✅ |
| `<leader>ld` | LSP: Goto the definition of the word under the cursor, if there's only one, otherwise show all options in Telescope (lsp_definitions) | ✅ |

## neo-tree

| Keystroke      | Description |  Status |
| ----------- | ----------- | ----------- |
| `\` | Toggle the tree view | ✅ |

## Legend

| Symbol      | Description |
| :-----------: | ----------- |
| ✅ | Comfortable |
| 🤷‍♂️ | Not sure |
| 🕵️‍♂️ | To change |
