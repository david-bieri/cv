# David Bieri — CV

This repository is the **master CV**. The Overleaf project is linked to it with Overleaf's GitHub sync, so the two stay in step. Dated application CVs in the career repo are frozen as-sent copies, not masters.

## Files

| File | What it is | Edit it? |
|---|---|---|
| `main.tex` | The CV: preamble, every section except media | Yes, in Overleaf or by PR |
| `media_section.tex` | Media coverage, pulled in by `\input{media_section}` | **No.** Generated; see below |

## Working in Overleaf

- **Before editing:** Menu → GitHub → *Pull GitHub changes into Overleaf*, so you start from the latest version (a regenerated media section arrives this way).
- **After editing:** Menu → GitHub → *Push Overleaf changes to GitHub*, with a short message.
- If Overleaf reports a conflict, don't overwrite; pull first, then push.

## The media section

`media_section.tex` is written by `tools/build_cv_media.py` in the website repo (`david-bieri/david-bieri.github.io`) from `data/media.csv`, which also drives www.david-bieri.com/media.html. Any change made by hand here is lost at the next regeneration. To change an entry, change `media.csv` in the website repo, then, with both repos checked out side by side:

```
python3 tools/build_cv_media.py > ../cv/media_section.tex
```

and open a PR here. After it merges, pull it into Overleaf.

### Why the PDF shows only the latest years

The file always holds every year, but line `\newcommand{\CVmediaRecent}{2}` in the preamble of `main.tex` limits what prints:

- With **2** (the default), the two most recent years print in full, followed by one line, "Earlier coverage (2014–…), N items, is listed in the online archive." The older years are still in the file inside an `\ifnum … \fi` block that LaTeX skips.
- **Delete that line, or set it to 99,** and every year prints.
- The split point is fixed when the file is generated, after the second year. Setting the number to 3 therefore prints *everything*, not three years. For a three-year cut, regenerate with `CV_RECENT=3 python3 tools/build_cv_media.py > ../cv/media_section.tex` and set `\CVmediaRecent{3}` in `main.tex`.

The summary paragraph at the top of `main.tex` ("over 280 media appearances since 2014") is hand-written; check it when the count passes a round number.

## Publishing the PDF

Recompile in Overleaf, download the PDF, and overwrite `bieri-cv.pdf` at the root of the website repo (www.david-bieri.com/bieri-cv.pdf). Keep that name; never date or rename it.
