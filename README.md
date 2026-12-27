# Classical and Statistical Thermodynamics

A LaTeX transcription of Ashley H. Carter, *Classical and Statistical Thermodynamics*, re-set on A4 (the printed page is smaller). The structure follows [Theory-of-Elasticity](https://github.com/Gauss963/Theory-of-Elasticity).

Compile with:

```
tectonic main.tex
```

## Structure

In the scan, PDF page = book page + 14.

| File | Contents |
|---|---|
| `main.tex` | Preamble and macros, cover, title page, contents; inputs all other files |
| `preface.tex` | Preface and acknowledgments (book pp. xiv–xvi) |
| `chapter1.tex` | The Nature of Thermodynamics (pp. 1–18) |
| `chapter2.tex` | Equations of State (pp. 19–34) |
| `chapter3.tex` | The First Law of Thermodynamics (pp. 35–50) |
| `chapter4.tex` | Applications of the First Law (pp. 51–66) |
| `chapter5.tex` | Consequences of the First Law (pp. 67–84) |
| `chapter6.tex` | The Second Law of Thermodynamics (pp. 85–106) |
| `chapter7.tex` | Applications of the Second Law (pp. 107–126) |
| `chapter8.tex` | Thermodynamic Potentials (pp. 127–148) |
| `chapter9.tex` | The Chemical Potential and Open Systems (pp. 149–168) |
| `chapter10.tex` | The Third Law of Thermodynamics (pp. 169–180) |
| `chapter11.tex` | The Kinetic Theory of Gases (pp. 181–212) |
| `chapter12.tex` | Statistical Thermodynamics (pp. 213–232) |
| `chapter13.tex` | Classical and Quantum Statistics (pp. 233–260) |
| `chapter14.tex` | The Classical Statistical Treatment of an Ideal Gas (pp. 261–276) |
| `chapter15.tex` | The Heat Capacity of a Diatomic Gas (pp. 277–290) |
| `chapter16.tex` | The Heat Capacity of a Solid (pp. 291–304) |
| `chapter17.tex` | The Thermodynamics of Magnetism (pp. 305–330) |
| `chapter18.tex` | Bose-Einstein Gases (pp. 331–352) |
| `chapter19.tex` | Fermi-Dirac Gases (pp. 353–372) |
| `chapter20.tex` | Information Theory (pp. 373–390) |
| `appendixA.tex` | Review of Partial Differentiation (pp. 391–400) |
| `appendixB.tex` | Stirling's Approximation (pp. 401–402) |
| `appendixC.tex` | Alternative Approach To Finding the Boltzmann Distribution (pp. 403–406) |
| `appendixD.tex` | Various Integrals (pp. 407–412) |
| `bibliography.tex` | Bibliography (pp. 413–416) |
| `answers.tex` | Answers to Selected Problems (pp. 417–423) |
| `bookindex.tex` | Index (pp. 424–432); not named `index.tex`, because that is also a TeX package file |
| `endpapers.tex` | Conversion factors, and the table of statistics and distributions |
| `figures/figN-MM.tex` | One `tikzpicture` per figure. Figures 1.1 and 12.5 are photographs, cropped from the scan (`fig1-01.jpg`, `fig12-05.jpg`). |
| `cover/` | The cover, included as a full page |

The whole book is transcribed. The scan has no title or copyright page; the title page here is made from the cover and the preface.

## Conventions

- **Numbers** of equations, figures, tables and problems are given as printed: `\eqn{1.2}`, `\figcaption{1.2}{...}`, `\tabcaption{8.1}{...}`, `\begin{problem}{1-1}`.
- **References** (`\er`, `\fr`, `\tr`, `\sr`, `\chr`, `\probr`) are links to their target.
- **Page anchors:** `\origpage{n}` marks where page *n* of the book begins, for the index. `\iref{40}{40--43}` in the index links to it. The index gives the page numbers of the printed book.
- **Figures** use pixels of the scanned page as coordinates (style `scan`), so a drawing can be laid over the scan directly.
- **Notation:** `\pdc{u}{T}{v}` is a partial derivative at constant *v*; `\dbar Q` is the inexact differential.
- **Transcription notes** (`\ednote`) are footnotes marked §. The book's own footnotes are marked \*, †.

## Checks

- Equations, figures, tables, problems and book pages are complete and in sequence (pages 1–432). The book itself has no Equation (20.23), and numbers two problems of Chapter 17 wrongly.
- Every chapter, the appendices, the bibliography and the answers were read against the scan twice, the second time by a reader who had not transcribed them, and compared with the scan's OCR text for missing words. The index was read once, then checked against the OCR text and by searching the pages it refers to.
- Every figure was laid over the scan. Where the scan is tilted, the drawing is upright.
- Many commas and semicolons in the scan have lost their tails and look like full stops; they were restored from the sense.
- 57 apparent misprints are kept as printed, each with a § note on its page.
- Answers in the back of the book are kept as printed, without notes, even where a recalculation disagrees: 4-1(c), 6-2(a), 7-2, 7-3(c), 7-7 (unit), 7-16, 12-11, 19-7(a) and (c), 20-6. Not every answer was recalculated.

# Classical-and-Statistical-Thermodynamics
