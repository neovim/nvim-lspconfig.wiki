
### Manually

The installation instructions for each server are in [server_configurations.md](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md). For the vast majority of servers, this is a one-time, one-line installation (`npm i -g pyright`, `dnf install clang-tools-extra`, `brew install lua-language-server`, etc.). It is preferred to use your system package manager as this will handle automatic updates for you. Installing servers manually and ensuring they are on your path minimizes the point of failure, and makes it easier to debug server breakage.

### Automatically

Use [nvim-lsp-installer](https://github.com/williamboman/nvim-lsp-installer). After adding both lspconfig and `nvim-lsp-installer` to your packages, the integration is seamless.

```
require("nvim-lsp-installer").setup{}
require('lspconfig').pyright.setup {}
```

Then run `:LspInstall pyright`, and pyright should now be available.

If you want to ensure a reproducible setup, where all language servers are installed automatically:

```lua
local servers = { "sumneko_lua", "rust_analyzer" },
require("nvim-lsp-installer").setup {
  ensure_installed = servers
}

local lspconfig = 

for _, lsp in ipairs(servers) do
  require('lspconfig').setup {}
end
```