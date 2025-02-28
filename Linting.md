# This info is outdated, see [#3473](https://github.com/neovim/nvim-lspconfig/issues/3473)

---

# Integrating linting from non-language server sources

Many languages do not have available language server support. As of Neovim 0.6, diagnostics from language servers are only one source for the generic diagnostic module. Diagnostics can be populated from other sources, just as dedicated linting programs which do not adhere to the language server protocol via small, adapter plugins or language servers. Additional plugins can be installed to get more information about code.

* [ALE](https://github.com/dense-analysis/ale) supports a wide array of linters and language servers, and outputs to Neovim diagnostics by default in Neovim 0.6+.
* [nvim-lint](https://github.com/mfussenegger/nvim-lint) adapts dedicated linter output format to Neovim diagnostics, to provide linting from linter programs that are not language servers.

## Alternatives:

### Adapter language servers

* [efm-langserver](https://github.com/mattn/efm-langserver)
* [diagnostic-languageserver](https://github.com/iamcco/diagnostic-languageserver)
