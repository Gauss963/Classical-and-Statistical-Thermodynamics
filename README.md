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
| `main.tex` | Preamble and macros, cover, title page, contents; inputs the preface and the chapters |
| `preface.tex` | Preface and acknowledgments (book pp. xiv–xvi) |
| `chapter1.tex` | The Nature of Thermodynamics (pp. 1–18) |
| `chapter2.tex` | Equations of State (pp. 19–34) |
| `chapter3.tex` | The First Law of Thermodynamics (pp. 35–50) |
| `chapter4.tex` | Applications of the First Law (pp. 51–66) |
| `chapter5.tex` | Consequences of the First Law (pp. 67–84) |
| `chapter6.tex` | The Second Law of Thermodynamics (pp. 85–106) |
| `chapter7.tex` | Applications of the Second Law (pp. 107–126) |
| `chapter8.tex` | Thermodynamic Potentials (pp. 127–148) |
| `figures/figC-NN.tex` | One `tikzpicture` per figure. Figure 1.1 is a photograph, cropped from the scan (`fig1-01.jpg`). |
| `cover/` | The cover, included as a full page |

Chapters 9–20, the appendices, the bibliography, the answers and the index are not transcribed yet. The scan has no title or copyright page; the title page here is made from the cover and the preface.

## Conventions

- **Numbers** of equations, figures, tables and problems are given as printed: `\eqn{1.2}`, `\figcaption{1.2}{...}`, `\tabcaption{8.1}{...}`, `\begin{problem}{1-1}`.
- **References** (`\er`, `\fr`, `\tr`, `\sr`, `\chr`, `\probr`) become links as soon as their target exists; references to later chapters print as plain numbers until then.
- **Page anchors:** `\origpage{n}` marks where page *n* of the book begins, for the index.
- **Figures** use pixels of the scanned page as coordinates (style `scan`), so a drawing can be laid over the scan directly.
- **Notation:** `\pdc{u}{T}{v}` is a partial derivative at constant *v*; `\dbar Q` is the inexact differential.
- **Transcription notes** (`\ednote`) are footnotes marked §. The book's own footnotes are marked \*, †.

## Checks

- Equations 1.1–8.40, figures, tables, problems and book pages 1–148 are complete and in sequence.
- Every chapter was read against the scan twice, the second time by a reader who had not transcribed it, and compared with the scan's OCR text for missing words.
- Every figure was laid over the scan. Where the scan is tilted, the drawing is upright.
- Many commas and semicolons in the scan have lost their tails and look like full stops; they were restored from the sense.
- 25 apparent misprints are kept as printed, each with a § note on its page.

# Classical-and-Statistical-Thermodynamics
