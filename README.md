# omni_models

LaTeX source for **Small Corrections Recover Speech Retrieval Performance in Omni Models Across Low-Resource Languages and Spontaneous Speech**.

## Build

The main document is `main.tex`. Compile with pdfLaTeX and BibTeX, or run:

```sh
latexmk -pdf main.tex
```

## Project files

- `main.tex` assembles the manuscript.
- `front.tex` contains the abstract, introduction and research questions.
- `sec*.tex` contain the methodology, results, discussion, related work and conclusion.
- `refs.bib` contains the bibliography. `main.bbl` is the current generated bibliography. `citation-audit.tsv` records citation sources and verification status.
- `appendix.tex` and `apptab/` contain supplementary material and tables.
- The figure PDFs, `acl.sty` and `acl_natbib.bst` are included for compilation.

For Overleaf, use `main.tex` as the main document and pdfLaTeX as the compiler.
