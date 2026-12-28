# tree-sitter-bibtex

[![CI](https://github.com/grammar-grove/tree-sitter-bibtex/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-bibtex/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for BibTeX, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

The grammar starts from the source files of
[latex-lsp/tree-sitter-bibtex](https://github.com/latex-lsp/tree-sitter-bibtex) at commit
`8d04ed27b3bc7929f14b7df9236797dab9f3fa66`. Upstream history holds `examples/biblatex-examples.bib`, which is under the
LaTeX Project Public License, so it was not carried over, and the tests here were written anew. The repository is not
a fork: do not merge upstream into it.

The grammar is modified from [Aerijo/tree-sitter-bibtex](https://github.com/Aerijo/tree-sitter-bibtex) and adapted
from the PEG grammar of [aclements/biblib](https://github.com/aclements/biblib); see `LICENSE` for their copyright
lines.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE). The copyright lines cover the upstream grammar (Patrick Förster), the grammar it is modified from
(Benjamin Gray) and the PEG grammar it is adapted from (Austin Clements).
