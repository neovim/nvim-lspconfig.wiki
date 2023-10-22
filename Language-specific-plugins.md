Nvim-lspconfig is meant to implement basic configuration and settings for most language servers. The beauty of the language server protocol, is most language servers should expose their entire functionality without any special per-server treatment.

Some servers send requests outside of the language server protocol specification to extend the functionality of the protocol. Eclipse JDTLS is one such example. An ecosystem of per language plugins is forming around neovim's core implementation to provide an enhanced experience compared to nvim-lspconfig. We recommend you install these plugins if you are using the language in question. Here are some recommendations:

* [nvim-jdtls](https://github.com/mfussenegger/nvim-jdtls) (Java's [Eclipse JDT](https://github.com/eclipse/eclipse.jdt.ls))
* [nvim-metals](https://github.com/scalameta/nvim-metals) (Scala's [Metals](https://scalameta.org/metals/))
* [flutter-tools.nvim](https://github.com/akinsho/flutter-tools.nvim) ([Flutter](https://flutter.dev/))
* [neodev.nvim](https://github.com/folke/neodev.nvim) (Neovim api and docs support for lua)
* [rust-tools.nvim](https://github.com/simrat39/rust-tools.nvim/) (Rust's [rust-analyzer](https://rust-analyzer.github.io/))
* [mrcjkb/ferris.nvim](https://github.com/mrcjkb/ferris.nvim/) (A "no-`setup`" fork of `rust-tools.nvim` that removes the dependency on `lspconfig`)
* [vxpm/ferris.nvim](https://github.com/vxpm/ferris.nvim/) (A rust-analyzer client plugin geared towards people who prefer to set up the LSP client manually)
* [crates.nvim](https://github.com/Saecki/crates.nvim) (Rust - helps managing crates.io dependencies in Cargo.toml)
* [typescript-tools.nvim](https://github.com/pmizio/typescript-tools.nvim) (Lua port of the typescript VSCode plugin, adding many off-spec featuers)
* [typescript.nvim](https://github.com/jose-elias-alvarez/typescript.nvim) (**[Deprecated](https://github.com/jose-elias-alvarez/typescript.nvim/issues/80)** - Support for tsserver's off-spec features)
* [lean.nvim](https://github.com/Julian/lean.nvim) ([Lean](https://leanprover.github.io/))
* [SchemaStore.nvim](https://github.com/b0o/SchemaStore.nvim) (jsonls): Note, this provides schemas for jsonls but still depends on lspconfig.
* [grammar-guard.nvim](https://github.com/brymer-meneses/grammar-guard.nvim) (ltex-ls)
* [omnisharp-extended-lsp.nvim](https://github.com/Hoffs/omnisharp-extended-lsp.nvim) (omnisharp) Add support for decompiling.
* [com.cloudedmountain.ide.neovim](https://github.com/Domeee/com.cloudedmountain.ide.neovim) (omnisharp) Add support for unity.
* [csharpls-extended-lsp.nvim](https://github.com/chen244/csharpls-extended-lsp.nvim) (csharp_ls) Add support for decompiling.
* [clangd_extensions.nvim](https://github.com/p00f/clangd_extensions.nvim) Clangd's extra features (inlay hints, type hierarchy, ...etc) for C and C++
* [Ionide](https://github.com/ionide/Ionide-vim) for [F#](https://fsharp.org)
* [deno-nvim](https://github.com/sigmaSd/deno-nvim) (Deno's lsp)
* [haskell-tools.nvim](https://github.com/MrcJkb/haskell-tools.nvim) (Haskell's [haskell-language-server](https://haskell-language-server.readthedocs.io/en/latest/))
* [ng.nvim](https://github.com/joeveiga/ng.nvim) ([angularls](https://github.com/angular/vscode-ng-language-service) custom features, e.g. go to component template, go to component from template, etc.)
* [ltex_extra.nvim](https://github.com/barreiroleo/ltex_extra.nvim) (ltex-ls) support for actions such as "add to dictionary"