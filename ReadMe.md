# IISE Annual Conference LaTeX Template

A LaTeX template for preparing manuscripts for the Institute of Industrial and Systems Engineers (IISE) Annual Conference. Version 2.0 is built on the official IISE class file `iise.cls` (IISE Annual Conference & Expo 2027) and adds layout adjustments in the preamble for a more compact paper. The class file itself is unchanged.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## 🚀 Quick Links

- **[Open in Overleaf](https://www.overleaf.com/project/6944ba0bfb0cbf04f1d184d3)** - Start using the template immediately (no installation required)
- **[GitHub Repository](https://github.com/bankh/IISE-Annual-Conference-LaTex-Template)** - Download and customize locally

## Features

- ✅ **Official IISE class** - `iise.cls` as distributed by IISE for the 2027 conference
- ✅ **Blind review and final versions from one switch** - the `review` class option
- ✅ **IEEE reference order** - BibTeX with `ieeetr`, numbered in order of citation
- ✅ **Compact layout** - microtype, tighter caption and float spacing, no gaps between references
- ✅ **Examples included** - figure, table, equation, bullets, and citations
- ✅ **Official guide included** - the unchanged IISE guide in `official/`

## Quick Start

### Option 1: Use Overleaf (Easiest - No Installation Required)

1. Click **[Open in Overleaf](https://www.overleaf.com/project/6944ba0bfb0cbf04f1d184d3)**
2. Make a copy of the project to your Overleaf account
3. Start editing and compile with one click!

### Option 2: Local Installation

#### Prerequisites

You need a LaTeX distribution installed. The template uses `\RemoveFromHook`, so the LaTeX kernel must be from 2020-10 or newer (TeX Live 2021 or later, or an up-to-date MiKTeX).

- **Windows**: [MiKTeX](https://miktex.org/) or [TeX Live](https://www.tug.org/texlive/)
- **macOS**: [MacTeX](https://www.tug.org/mactex/)
- **Linux**: TeX Live (`sudo apt-get install texlive-full`)

#### Compilation

Keep `iise.cls` and `IISE_Figure.pdf` in the same folder as the `.tex` file.

```bash
latexmk -pdf "IISE Annual Conference Template.tex"
```

Or run the steps by hand (the `bibtex` step is needed only when you use `references.bib`):

```bash
pdflatex "IISE Annual Conference Template.tex"
bibtex "IISE Annual Conference Template"
pdflatex "IISE Annual Conference Template.tex"
pdflatex "IISE Annual Conference Template.tex"
```

## Blind Review and Final Versions

The first line of the template selects the version.

```latex
\documentclass[review]{iise}% manuscript submitted for review
%\documentclass{iise}% use this for final manuscript
```

With the `review` option, the class:
- Shows the Abstract ID (`\abstractID{...}`) below the title
- Hides the author names and affiliations
- Leaves out the header on pages 2 and after

Without the option, the class:
- Shows the authors from `\author{...}`
- Puts the author last names from `\authorlist{...}` in the header on pages 2 and after

Text that differs between the two versions, such as the Acknowledgements, goes in an `\ifreviewmode` block, which follows the class option.

```latex
\section*{Acknowledgements}
\ifreviewmode
Acknowledgements are purposely removed for blind review to maintain anonymity.
\else
This work was supported by ...
\fi
```

## Title Page

Fill in these commands in the preamble.

```latex
\conference{Proceedings of the IISE Annual Conference \& Expo 2027\\
F. Aqlan, S. Srinivas, S. Thyagarajan, eds.}% Do not change this line.

\title{\titlesize Your Paper Title}

\author{
First Author\\Organization\\Location \\
\vspace{0.3cm}% Space between authors with a different affiliation.
Second Author\\Organization\\Location}
\authorlist{Last Name 1, Last Name 2 and Last Name 3}% Header on pages 2 and after (final version)
\abstractID{1234}% Abstract ID assigned by the conference management system
```

Then the document starts with:

```latex
\begin{document}
\maketitle

\begin{abstract}
Your abstract (max 250 words).
\end{abstract}

\section*{Keywords}
Three to five keywords
```

## Layout Adjustments

`iise.cls` is used as IISE distributes it. These settings in the template preamble make the paper more compact.

| Setting | Effect |
| --- | --- |
| `\usepackage{microtype}` | Tighter, cleaner line breaks |
| `\captionsetup[table]{..., skip=10pt}` | Table captions above the table, 10pt from it |
| `\captionsetup[figure]{..., skip=10pt}` | Figure captions below the figure, 10pt from it |
| `\textfloatsep`, `\floatsep` = 12pt | Less space around and between floats |
| `\hypersetup{colorlinks=true, linkcolor=black, ...}` | Clickable links that print as plain text |
| `\RemoveFromHook{begindocument}[iise]` | Drops the class's `plainnat` (author-year) style so `ieeetr` can be used |
| `\bibsep` = 0pt and `\AtBeginEnvironment{thebibliography}` | No space between references |

## Formatting Rules (Official IISE Guide)

### Page Layout
- **Page Size**: 8.5" × 11" (Letter)
- **Margins**: 1.00" on all sides
- **Page Limit**: 6 pages maximum, including title and author data, references, figures, and tables
- **Spacing**: Single line-spacing with full-justified text
- **Paragraphs**: No indentation, a single blank line between paragraphs
- **First page header**: Conference proceedings editors' information (set by `\conference{...}`)
- **Header on pages 2 to 6**: None for initial submission. Author last names for the final version.
- **Footers and page numbers**: None

### Title, Abstract, and Keywords
- **Paper title**: 16-point, Times New Roman, bold, centered, upper and lower case
- **Abstract ID** (initial submission): 12-point, Times New Roman, bold, centered
- **Abstract heading**: 12-point, Times New Roman, bold, centered
- **Abstract text**: 10-point, Times New Roman, full-justified, max 250 words
- **Keywords**: three to five, in a section without a number
- Leave space on the first page for author names and organizations so the 6-page limit holds if the paper is accepted

### Sections and Text
- **Section headings**: Numbered, 12-point, Times New Roman, bold, left-justified
- **Subsection headings**: Numbered, 10-point, Times New Roman, bold, left-justified
- **Regular text**: 10-point, Times New Roman, full-justified

### Figures, Tables, and Captions
- Place figures and tables in the main text, close to where they are introduced
- Number figures and tables independently
- **Table captions**: 10-point, above the table, centered (one line) or full-justified (more lines)
- **Figure captions**: 10-point, below the figure, centered (one line) or full-justified (more lines)

```latex
\begin{figure}[htb]
\centering
\includegraphics[width=3.5in]{your-figure}
\caption{Your figure caption}\label{fig:yourfigure}
\end{figure}
```

### Equations
- Centered and numbered in order of appearance, with the number in parentheses flush right
- Prepare equations with an equation editor, never as screenshots

### Acknowledgements
- Section without a number, named "Acknowledgements", immediately before the references

### References and Citations
- **Style**: IEEE
- **Numbering**: Sequential by order of occurrence (not alphabetical)
- **In text**: Numbers in square brackets, such as [1], [2, 3], and [1-4]

## Using BibTeX

The example in the template uses a hand-written `thebibliography` list, as the official guide does. To use `references.bib` instead, replace the `thebibliography` block with:

```latex
\bibliographystyle{ieeetr}
\bibliography{references}
```

Add entries to `references.bib`:

```bibtex
@article{yodo2016,
  author = {Yodo, N. and Wang, P.},
  title = {Resilience Allocation for Early Stage Design of Complex Engineered Systems},
  journal = {Journal of Mechanical Design},
  volume = {138},
  number = {9},
  pages = {091402 (10 pages)},
  month = {July},
  year = {2016},
  doi = {10.1115/1.4033990}
}
```

Cite them in the text:

```latex
\cite{yodo2016}               % [1]
\cite{ref1,ref2}              % [1, 2]
\cite{ref1,ref2,ref3,ref4}    % [1-4]
```

`iise.cls` loads `natbib` with the `numbers` and `sort&compress` options, so do not load the `cite` package.

## File Structure

```
IISE-Annual-Conference-LaTeX-Template/
├── IISE Annual Conference Template.tex   # Main LaTeX file (start here)
├── IISE Annual Conference Template.pdf   # Compiled template
├── iise.cls                              # Official IISE class file (unchanged)
├── IISE_Figure.pdf                       # Example figure used by the template
├── references.bib                        # BibTeX database (optional)
├── official/
│   ├── Paper_template_guide.tex          # Official IISE guide (unchanged, compiles next to iise.cls)
│   └── Paper_template_guide.pdf
├── ReadMe.md                             # This file
├── LICENSE
└── .gitignore
```

## Common Issues and Solutions

### Issue: `Undefined control sequence \RemoveFromHook`
**Solution**: Your LaTeX kernel is older than 2020-10. Update your TeX distribution.

### Issue: BibTeX reports "Illegal, another \bibstyle command"
**Solution**: Keep the `\RemoveFromHook{begindocument}[iise]` line in the preamble. Without it, `iise.cls` and your `\bibliographystyle{ieeetr}` both write a style.

### Issue: References not appearing
**Solution**: Run BibTeX (or `latexmk`) and cite each reference in the text with `\cite{}`.

### Issue: The paper is over 6 pages
**Solution**: The limit includes references, figures, and tables. Shrink figures, shorten text, or move material out of the paper.

### Issue: PDF not updating
**Solution**: Delete auxiliary files (`.aux`, `.bbl`, `.blg`) and recompile, or run `latexmk -C`.

## Requirements

`iise.cls` loads `geometry`, `pslatex` (Times), `graphicx`, `fancyhdr`, `amsmath`, `amssymb`, `natbib`, `hyperref`, `titlesec`, `caption`, `enumitem`, and `abstract`. The template adds `multirow`, `xcolor`, `booktabs`, `url`, `etoolbox`, and `microtype`. All are part of standard LaTeX distributions.

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test compilation thoroughly
5. Submit a pull request with clear description

## Version History

- **v2.0** (2026-12-17)
  - Rebuilt on the official IISE class file `iise.cls` (2027 conference)
  - Blind and final versions from the `review` class option
  - Layout adjustments in the preamble (microtype, caption and float spacing, compact references)
  - IEEE reference order with BibTeX (`ieeetr`) despite the class's `plainnat` default
  - Official IISE guide added in `official/`
- **v1.0** (2025-11-14)
  - Initial release
  - Blind review support
  - BibTeX integration
  - Full IISE compliance

## License

This template is released under [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). `iise.cls`, `IISE_Figure.pdf`, and the files in `official/` are IISE's originals, included unchanged.

You are free to:
- **Share** — copy and redistribute the material
- **Adapt** — remix, transform, and build upon the material

Under the following terms:
- **Attribution** — You must give appropriate credit

## Contact

**Author**: Hasan Sinan Bank  
**Email**: sinan.bank@colostate.edu  
**Repository**: https://github.com/bankh/IISE-Annual-Conference-LaTex-Template

## Acknowledgements

This template is based on the official IISE Annual Conference template and formatting guidelines. Special thanks to the IISE community for feedback and contributions.

## Support

If you encounter issues or have questions:
1. Check this ReadMe thoroughly
2. Review the comments in the `.tex` file
3. Open an issue on GitHub
4. Contact the author via email

---

**Happy writing! 📝**
