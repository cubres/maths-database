# Bulgarian olympiad mathematics problems

Problems and solutions from Bulgarian mathematics competitions and selection tests, typeset in LaTeX, mostly in Bulgarian. The collection is not complete.

## What is here

| Path | Contents |
|---|---|
| [0624a624-047a-4d05-888f-b6cacb9f465e.tex](0624a624-047a-4d05-888f-b6cacb9f465e.tex) | One large document with problems, solutions and marking schemes. Its section headings name years from 2003 to 2024, including Турнир „Атанас Радев“ (Ямбол) and EGMO selection tests. |
| [klasirane/EMT/](klasirane/EMT) | ЕМТ problems and solutions, one file per year and grade, with figures in `assets/`. Years 2007, 2008, 2017 to 2019 and 2022 to 2025. |
| [images/](images) | Figures of the large document. |

## How to build

The large document needs XeLaTeX:

```bash
xelatex 0624a624-047a-4d05-888f-b6cacb9f465e.tex
```

It refers to 442 pictures and 277 of them are in the repository, so 165 figures are missing from a fresh build.

The files under `klasirane/` are fragments without a preamble. To compile one, `\input` it in your own document with Cyrillic and `graphicx` support. Some figures are SVG and need converting first.

## Sources

The files under `klasirane/EMT/` are transcriptions of the official files published on [Klasirane.com](https://klasirane.com). Each one records the source links and SHA-256 checksums in its header. Point values, spelling and visible misprints are kept as in the source.

The problems belong to their authors and the competition organisers.
