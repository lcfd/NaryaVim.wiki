The `<leader>` key is `<Space>`.

## Generic

| Keystroke      | Description | Status |
| ----------- | ----------- | ----------- |
| `<leader>aa` | Go to the start of the line  | ✅ |
| `<leader>ee` |    Go to the end of the line    | ✅ |
| `<leader>1` | Toggles the current line using linewise comment | ✅ [Link](https://github.com/numToStr/Comment.nvim#-usage) | 
| `<leader>2` | Toggles the current line using blockwise comment | 🤷‍♂️ |
| `<leader>bc` | Close gracefully the current buffer | ✅ |
| `<S-l>` | Go to the next buffer | ✅ |
| `<S-h>` | Go to the previous buffer | ✅ |
| `<leader>gg` | Open the Git panel (Neogit) | ✅ |
| `<leader>df` | Format the current buffer | ✅ |

## Telescope

| Keystroke      | Description |  Status |
| ----------- | ----------- | ----------- |
| `<leader>ff` | Files: Lists files in your current working directory, respects .gitignore (find_files) | ✅ |
| `<leader>fo` | Files: Lists previously open files (oldfiles) | ✅ |
| `<leader>fi` | Files: Live fuzzy search inside of the currently open buffer (current_buffer_fuzzy_find) | ✅ |
| `<leader>fb` | Files: Lists open buffers in current Neovim instance (buffers) | ✅ |
| `<leader>fw` | Files: Search for a string in your current working directory and get results live as you type, respects .gitignore (live_grep) | ✅ |
| `<leader>fh` | Lists available help tags and opens a new window with the relevant help info on <CR> (help_tags) | ✅ |
| `<leader>fm` | Files: Synchronized creation, deletion, renaming, and moving of files and folders. (file_browser) | ✅ [Link](https://github.com/nvim-telescope/telescope-file-browser.nvim#mappings)|
| `<leader>gb` | Git: Lists all branches | ✅ |
| `<leader>gc` | Git: Lists git commits with diff preview, checkout action | ✅ |
| `<leader>gs` | Git: Lists current changes per file with diff preview and add action | ✅ |
| `<leader>lo` | LSP: Lists LSP document symbols in the current buffer (lsp_document_symbols) | ✅ |
| `<leader>lr` | LSP: Lists LSP references for word under the cursor (lsp_references) | ✅ |
| `<leader>ld` | LSP: Goto the definition of the word under the cursor, if there's only one, otherwise show all options in Telescope (lsp_definitions) | ✅ |

## nvim-tree

| Keystroke      | Description |  Status |
| ----------- | ----------- | ----------- |
| `<leader>tt` | Toggle the tree view | ✅ |
| `<leader>tf` | Focus the tree view | ✅ |
| `<leader>tc` | Close the tree view | ✅ |

## Legend

| Symbol      | Description |
| :-----------: | ----------- |
| ✅ | Comfortable |
| 🤷‍♂️ | Not sure |
| 🕵️‍♂️ | To change |
