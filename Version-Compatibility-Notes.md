As of writing, Neovim `0.10` is the recommended version, even though we are compatible with `0.9.x`. As such, if you are running a version earlier than `0.10`, certain configuration changes are suggested

### Output Panel Showing When Searching in 0.9.x
Neovim `0.10` changed the behavior when searching for a non-existent string. In `0.9.x`, searching for a non-existent string
emits two messages to the `messages` channel, which will cause it to open if it is not already. Some users may find this
bothersome. It can be worked around by adding `set shortmess+=s` to your vscode configuration in `init.vim` (or
`vim.opt.shortmess:append('s')` if using `init.lua`). 