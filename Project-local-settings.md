## Use server-specific features

There are server configs for many LSP servers. For instance for the [lua-language-server](https://github.com/LuaLS/lua-language-server) there is a project/workspace-relative [config file](https://github.com/LuaLS/lua-language-server/wiki/Configuration-File) called `.luarc.json` that is loaded from a root path of a workspace.

## Use 'exrc' (project-local `.nvim.lua` or `.nvim/`)

See `:help 'exrc'`: [https://neovim.io/doc/user/options.html#'exrc'](https://neovim.io/doc/user/options.html#'exrc')