# Notes → LaTeX

Turns handwritten maths and science notes (PDFs, scans or phone photos) into clean, compilable
LaTeX, a PDF and a static study website. The transcription runs in Claude Code on an existing
Claude subscription, so there is no API key and no per-page cost.

![Generated study site for a vector calculus course](docs/images/site-vektorfalt.png)

*A page of the generated site for a course in vector fields (`./notes site vektorfalt`): one view
per lecture, plus theorems and definitions, a proof list, exercises and flashcards.*

## What it does

- **Transcribes whole pages:** equations, units, chemistry, theorem boxes and lists, not just
  single formulas. Uncertain readings are highlighted yellow and listed after each build.
- **Compiles reliably:** every page shares a fixed preamble, and compile errors are mapped back to
  the line in the page they came from, so they can be fixed and rebuilt.
- **Builds study material:** an exam proof list, exercises with and without solutions, Anki
  flashcards, and a proofreading sheet that puts the handwriting next to the transcription.
- **Publishes a website:** one static page per document with search and cross-linked theorem
  references, ready for GitHub Pages or any static host.

## How it works

```
notes-in/ (PDF, JPG, PNG, HEIC, WebP)
   │  ./notes prepare    split pages, skip blank ones, fix orientation, boost contrast
   ▼
/transcribe              Claude Code reads each page and writes pages/pN.tex
   │  ./notes build      insert into the fixed preamble, crop figures, compile with XeLaTeX
   ▼
output/<name>/           <name>.pdf, <name>.tex, figures/
   │  ./notes extras / review / site
   ▼
study PDFs, Anki deck, proofreading sheet, site/<name>/index.html
```

The design and its trade-offs (why Claude rather than classic OCR, why Claude Code rather than
the API) are in [PLAN.md](PLAN.md).

## Quick start

Needs Python 3, Claude Code, a TeX distribution with `latexmk` and `xelatex` (MacTeX or TeX Live),
and `pandoc` for the website.

```bash
cd backend
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

Put your notes in `notes-in/`, then in Claude Code, from the project root:

```
/transcribe notes-in/fysik-f3.pdf --title "Fysik 1, föreläsning 3"
```

Then build everything else in one go:

```bash
./notes all fysik-f3
```

The full usage guide (every command, option and output file) is in
[backend/README.md](backend/README.md).

## Repository layout

| Path | What it holds |
| --- | --- |
| `backend/app/pipeline/` | preprocessing, assembly, compilation, study material and the site builder |
| `backend/app/templates/` | the fixed LaTeX preamble and the site's HTML, CSS and JavaScript |
| `backend/tests/` | pytest suite |
| `.claude/skills/transcribe/` | the `/transcribe` skill and its transcription rules |
| `output/<name>/` | transcribed pages and hand-written extras per document (generated files are not versioned) |
| `notes` | the command-line entry point |

## Tests

```bash
cd backend && .venv/bin/python -m pytest tests
```

## Licence

[MIT](LICENSE)
