## Use server-specific features

There are server configs for many LSP servers. For instance for the [lua-language-server](https://github.com/LuaLS/lua-language-server) there is a project/workspace-relative [config file](https://github.com/LuaLS/lua-language-server/wiki/Configuration-File) called `.luarc.json` that is loaded from a root path of a workspace.

## Use 'exrc' (project-local `.nvim.lua`)

See `:help 'exrc'`. Local settings can be configured by enabling `:set exrc` in your init.vim
and creating a `.nvim.lua` file in the project directory. If Nvim is launched
in the same directory as `.nvim.lua`, it will evaluate your user configuration first,
followed by the local configuration. An example `.nvim.lua` is:

```lua
  local nvim_lsp = require('lspconfig')

  nvim_lsp.rust_analyzer.setup {
    root_dir = function()
      return vim.fn.getcwd()
    end
  }
```

After enabling 'exrc', Nvim will execute any `.nvim.lua`, `.nvimrc` or `.exrc` that you have added to the trust list and has not changed since you added it (Nvim will prompt you if it has changed).