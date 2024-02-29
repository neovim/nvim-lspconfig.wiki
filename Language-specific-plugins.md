Nvim-lspconfig is meant to implement basic configuration and settings for most language servers. The beauty of the language server protocol, is most language servers should expose their entire functionality without any special per-server treatment.

Some servers send requests outside of the language server protocol specification to extend the functionality of the protocol. Eclipse JDTLS is one such example. An ecosystem of per language plugins is forming around neovim's core implementation to provide an enhanced experience compared to nvim-lspconfig. We recommend you install these plugins if you are using the language in question. Here are some recommendations:

| LSP/Language |  Plugin | Description |
|-----|---------|-------------|
| jdtls | [nvim-jdtls](https://github.com/mfussenegger/nvim-jdtls) | Java's [Eclipse JDT](https://github.com/eclipse/eclipse.jdt.ls)  |
| Metals | [nvim-metals](https://github.com/scalameta/nvim-metals) | Scala's [Metals](https://scalameta.org/metals/)  |
| flutter| [flutter-tools.nvim](https://github.com/akinsho/flutter-tools.nvim) | [Flutter](https://flutter.dev/)  | 
| lua-language-server | [neodev.nvim](https://github.com/folke/neodev.nvim) | Neovim api and docs support for lua |
| luau-lsp | [luau-lsp.nvim](https://github.com/lopi-py/luau-lsp.nvim) | A [luau-lsp](https://github.com/JohnnyMorganz/luau-lsp/) extension to improve your experience in neovim. |
| rust-analyzer | [rust-tools.nvim](https://github.com/simrat39/rust-tools.nvim/) | **[Deprecated](https://github.com/simrat39/rust-tools.nvim/issues/422)** - Rust's [rust-analyzer](https://rust-analyzer.github.io/) |
| rust-analyzer | [mrcjkb/rustaceanvim](https://github.com/mrcjkb/rustaceanvim/) | [rust-tools.nvim](https://github.com/simrat39/rust-tools.nvim/) fork; no `lspconfig` dependency |
| rust-analyzer | [vxpm/ferris.nvim](https://github.com/vxpm/ferris.nvim/) | A rust-analyzer client plugin geared towards people who prefer to set up the LSP client manually  |
| rust-analyzer | [crates.nvim](https://github.com/Saecki/crates.nvim) | Rust - helps managing crates.io dependencies in Cargo.toml  |
| tsserver | [typescript-tools.nvim](https://github.com/pmizio/typescript-tools.nvim) | Lua port of the typescript VSCode plugin, adding many off-spec featuers |
| tsserver | [typescript.nvim](https://github.com/jose-elias-alvarez/typescript.nvim) |  **[Deprecated](https://github.com/jose-elias-alvarez/typescript.nvim/issues/80)** - Support for tsserver's off-spec features  |
| Lean language server | [lean.nvim](https://github.com/Julian/lean.nvim) | [Lean](https://leanprover.github.io/); Note: shouldn't be used along with `lspconfig` |
| jsonls | [SchemaStore.nvim](https://github.com/b0o/SchemaStore.nvim) |  Note, this provides schemas for jsonls but still depends on lspconfig. |
| ltex-ls | [grammar-guard.nvim](https://github.com/brymer-meneses/grammar-guard.nvim) |
| omnisharp | [omnisharp-extended-lsp.nvim](https://github.com/Hoffs/omnisharp-extended-lsp.nvim) |  Add support for decompiling. |
| omnisharp | [com.cloudedmountain.ide.neovim](https://github.com/Domeee/com.cloudedmountain.ide.neovim) |  Add support for unity. |
| csharp_ls | [csharpls-extended-lsp.nvim](https://github.com/chen244/csharpls-extended-lsp.nvim) |  Add support for decompiling. |
| clangd  | [clangd_extensions.nvim](https://github.com/p00f/clangd_extensions.nvim) | Clangd's extra features (inlay hints, type hierarchy, ...etc  |
| [F#](https://fsharp.org) | [Ionide](https://github.com/ionide/Ionide-vim) | F# Vim plugin based on FsAutoComplete and LSP protocol |
| deno | [deno-nvim](https://github.com/sigmaSd/deno-nvim) |  Deno's lsp |
| Haskell's [haskell-language-server](https://haskell-language-server.readthedocs.io/en/latest/) | [haskell-tools.nvim](https://github.com/MrcJkb/haskell-tools.nvim) | Haskell LSP client configuration; note: doesn't require `nvim-lspconfig`  |
| [angularls](https://github.com/angular/vscode-ng-language-service) | [ng.nvim](https://github.com/joeveiga/ng.nvim) |  custom features, e.g. go to component template, go to component from template, etc.  |
| ltex-ls | [ltex_extra.nvim](https://github.com/barreiroleo/ltex_extra.nvim) |  support for actions such as "add to dictionary" |
