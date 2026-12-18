# Paper Template

A minimal LaTeX manuscript template for Elsevier-style submissions, with a
sectioned source layout, bibliography, figure and model directories, and a
GitHub Actions workflow that compiles the PDF.

## Use this template

1. Create a new repository from this template on GitHub, or copy the folder.
2. Replace the metadata in `main.tex` (title, authors, affiliations, abstract,
   keywords, journal name).
3. Write the manuscript in the files under `SEC/`.
4. Add figures to `PIC/` and computational scripts or models to `MODELS/`.
5. Add references to `BIB.bib`.
6. Update `HIGHLIGHTS.tex` and `COVER_LETTER.tex` for the target journal.
7. Remove the example reference and placeholder text before submission.

## Structure

```text
.
├── main.tex                 # Main manuscript
├── SEC/
│   ├── 01-introduction.tex        # Introduction
│   ├── 02-formulation.tex         # Theory and formulation
│   ├── 03-implementation.tex      # Numerical implementation
│   ├── 04-examples.tex            # Numerical examples
│   ├── 05-conclusions.tex         # Conclusions
│   └── A-appendix.tex             # Appendix
├── BIB.bib                  # BibTeX database
├── HIGHLIGHTS.tex           # Journal highlights
├── COVER_LETTER.tex         # Cover letter
├── PIC/                     # Figures
├── MODELS/                  # Scripts, models, and data
├── requirements.txt         # Optional Python dependencies
├── .latexmkrc               # latexmk configuration (shell escape for minted)
└── .github/workflows/pdf.yml
```

## Compile locally

The manuscript uses `minted`, so LaTeX must be run with shell escape enabled.
The included `.latexmkrc` handles this automatically.

```bash
latexmk -pdf main.tex
```

Compile the highlights and cover letter separately:

```bash
latexmk -pdf HIGHLIGHTS.tex
latexmk -pdf COVER_LETTER.tex
```

A full TeX Live installation is recommended because the preamble uses packages
such as `elsarticle`, `minted`, `siunitx`, `fontawesome5`, and `algorithmicx`.

## GitHub Actions

The workflow in `.github/workflows/pdf.yml` compiles `main.tex` on every push
and pull request. On a push, it also publishes `main.pdf` as a release asset
under the `latest` tag.

If you rename `main.tex`, update the filename in the workflow as well.

## Python dependencies

`requirements.txt` contains optional packages for numerical examples and
post-processing:

```bash
pip install -r requirements.txt
```

## Making the repository a GitHub template

In the repository settings on GitHub, enable **Template repository**. New users
can then select **Use this template** to create an independent manuscript
repository.

## License

The template infrastructure is distributed under the terms in `LICENSE`.
Replace or adapt the license for your own manuscript and code as appropriate.
