# Caleb Liang — LaTeX Resume

Public version of my resume source and compiled PDF, maintained in LaTeX. The phone number is replaced with `[Phone number]`, and commented-out personal entries are removed from `resume.tex`.

**[View the resume](resume.pdf)** · [LinkedIn](https://www.linkedin.com/in/caleb-liang-2057b6217/)

## Files

| File | Purpose |
| --- | --- |
| [`resume.tex`](resume.tex) | Resume content and formatting, with a phone placeholder and no commented-out personal entries |
| [`resume.cls`](resume.cls) | Resume document class and layout commands |
| [`resume.pdf`](resume.pdf) | Compiled resume PDF |

This repository contains only the files from my `Caleb Resume` folder. LaTeX build logs and temporary files are excluded.

## Build

Install a LaTeX distribution such as TeX Live, TinyTeX, or MiKTeX, then run from the repository root:

```sh
pdflatex -interaction=nonstopmode -halt-on-error resume.tex
```

Or use `latexmk` if installed:

```sh
latexmk -pdf resume.tex
```

For Overleaf, upload `resume.tex` and `resume.cls`, set `resume.tex` as the main document, and use pdfLaTeX.

Edit `resume.tex` and rebuild `resume.pdf` together so the downloadable version matches the source. Keep the phone placeholder in both the source and the compiled PDF when publishing updates.

## Credits

The `resume.cls` template is credited to Trey Hunner (2010). Its original copyright and redistribution notice are preserved in the file. Resume content belongs to Caleb Liang; the template's redistribution terms apply to the class file.
