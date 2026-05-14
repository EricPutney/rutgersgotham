# Rutgers Gotham Beamer theme

A reusable Beamer theme layered on top of [`beamertheme-gotham`](https://gitlab.com/RomainNOEL/beamertheme-gotham) with the Rutgers red/charcoal palette, Inter sans, a banner title page, custom section transitions, flush-left frame titles, and a two-row footer with a section-progress bar.

## Files

```
beamer_template/
├── beamerthemerutgersgotham.sty   # the theme
└── README.md                      # this file
```

## Dependencies

- A TeX distribution with `beamer`, `beamertheme-gotham`, `appendixnumberbeamer`, and `tikz`.
- The Inter font family (`inter` package). The theme bypasses `\usepackage{inter}` to avoid `lgrenc.def` (babel-greek), but it still needs the `Inter-LF` `.fd` files that ship with the package.

## Loading the theme

The theme isn't installed in the TDS tree, so each deck needs to know where to find it. Easiest is a project-local `latexmkrc` that prepends the template dir to `TEXINPUTS`:

```perl
# latexmkrc
$ENV{'TEXINPUTS'} = '.:/home/eric/Documents/beamer_template:' . ($ENV{'TEXINPUTS'} // '');
$pdf_mode = 1;
$pdflatex = 'pdflatex -interaction=nonstopmode -shell-escape %O %S';
$bibtex_use = 2;
$clean_ext = 'nav snm vrb bbl blg run.xml bcf';
```

Alternatives: copy `beamerthemerutgersgotham.sty` into the project, or symlink it.

## Minimal usage

```latex
\documentclass[aspectratio=169]{beamer}
\usetheme{rutgersgotham}

\title[Short]{Long Title}
\author[Short]{Author Name}
\institute{Affiliation}
\date{May 2026}

\renewcommand{\TalkTag}{Pheno 2026}
\renewcommand{\TalkVenue}{Pittsburgh, May 2026}
\renewcommand{\TitleSubtitle}{An italic subtitle on the title slide}

% Optional corner logos on the title slide:
% \renewcommand{\TitleLeftLogo}{\includegraphics[height=14mm]{logos/left.png}}
% \renewcommand{\TitleRightLogo}{\includegraphics[height=20mm]{logos/right.png}}

\begin{document}
\maketitle

\section[Bkg]{Background}
\begin{frame}{First slide}
    Body.
\end{frame}

% --- end of main talk ---
\appendix
\InstallAppendixFootline   % info row only, no section label, no page count
\begin{frame}{References}
    \printbibliography[heading=none]
\end{frame}

\section[Backup]{Backup Slides}
\InstallBackupFootline     % "Backup" label, page count restarts at 1/N
\begin{frame}{Backup slide}
    \ldots
\end{frame}
\end{document}
```

## Knobs

| Macro | Default | Effect |
|---|---|---|
| `\TalkTag` | `Talk` | Bold-red prefix on the footer left cell |
| `\TalkVenue` | `Venue, Date` | Plain-grey trailing item on the footer left cell |
| `\TitleSubtitle` | empty | Italic red subtitle under the title-slide title |
| `\TitleLeftLogo` | empty | Top-left corner of title slide; expand to `\includegraphics{...}` |
| `\TitleRightLogo` | empty | Top-right corner of title slide |
| `\TitleAuthors` | `\insertauthor` | Author line on the title-page banner only (doesn't affect the footer's `\insertshortauthor`); override to list collaborators, bold a name, etc. |

## Footer variants

Three install functions cover the talk lifecycle. Each takes effect for every subsequent frame until another is called.

| Macro | Left cell | Right cell | Progress bar |
|---|---|---|---|
| `\InstallFootline` (default) | Talk tag · short author · venue | `N. SectionName ⏐ page / total` | yes, with section-end dots |
| `\InstallAppendixFootline` | same | *empty* | no |
| `\InstallBackupFootline` | same | `SectionName ⏐ page / total` | no; also resets the frame counter |

`\InstallBackupFootline` resets `framenumber` to 0, so any uncounted slides between `\appendix` and the backup section (e.g. a References frame under `\InstallAppendixFootline`) don't pollute the backup count. The first frame after the install becomes `1/N`, where `N` (read from `.aux` on the second compile, courtesy of `appendixnumberbeamer`) is the total frame count from this point to the end of the document.

## Section labels: long vs. short form

The theme reads `\section[short]{long}` as you'd expect:

- **Section transition pages** show the `long` form (via `\insertsection`) — descriptive titles, no overflow concerns since they fill the whole slide.
- **Footer section labels** show the `short` form (via `\insertsectionhead`) — fits the right-hand cell. Use `\section[Unsupervised ML]{Unsupervised Machine Learning}` to keep the footer concise without sacrificing the section page title.

In appendix mode (any `\section` after `\appendix`), the section transition page suppresses the leading `Section N` prefix — appendix sections aren't part of the talk's section count, so the number would be misleading.

## Compile gotchas

- **Two compiles** to settle: section-end frame list and total frame count flow through `.aux` / `.nav`. `latexmk` does both passes automatically; on a one-shot `pdflatex` the dots and totals won't be set on the first pass.
- **Force-rebuild after editing the `.sty`**: `latexmk` doesn't always notice changes to files reached via `TEXINPUTS`. Run `latexmk -g …` (or delete the `.aux`) the first time after a theme edit.
- **Don't** reload `\usepackage{inter}` — the theme already declares the family directly.
- **Don't** use `\frame[..., section]` for section pages — gotham's `section frame` template will overwrite our `section page` style. The theme injects a `[plain]` frame via `\AtBeginSection` instead.
- **Don't** redefine the beamer color named `footline` — beamer uses that name internally and white-on-white text is the symptom. The theme uses a separate color name `ftxt`.
- **Internal appendix flag is `\ifSBInAppendix`** (no `@`) so it can be read from template bodies expanded in document scope; don't shadow it.
