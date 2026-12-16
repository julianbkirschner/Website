# juliankirschner.com

Source for my personal website. Built with [Quarto](https://quarto.org), hosted on GitHub Pages.

## What is where

| File | What it is |
|---|---|
| `index.qmd` | Home page |
| `research.qmd` | Papers |
| `cv.qmd` | CV |
| `notes.qmd` | The list of notes (fills itself from the `notes/` folder) |
| `notes/` | One `.qmd` file per note |
| `styles.scss` | Fonts and colours |
| `_quarto.yml` | Site title, menu, settings |
| `CNAME` | The custom domain |

## Preview on my computer

Open this folder in VS Code (with the Quarto extension installed), open the Terminal and run:

    quarto preview

A browser tab opens and updates as I save files.

## Write a note

1. Copy `notes/_template.qmd` to a new file in `notes/`, for example `notes/generic-individualism.qmd`.
2. Fill in the title, description and date, and write.
3. While `draft: true` is in the header, the note shows in the preview but not on the public site.
4. To publish it, delete the `draft: true` line and publish (see below).

## Publish

In the VS Code Terminal, run:

    quarto publish gh-pages

This builds the site and puts the result on the `gh-pages` branch, which GitHub serves at juliankirschner.com. It takes a minute or two to appear.

Publishing does not save the source files. To back those up, commit and push in the Source Control panel as well.

## Optional extras

- Full CV as a download: export it as `cv.pdf` into this folder and add the line `[Download the full CV (PDF)](cv.pdf)` near the top of `cv.qmd`. Consider removing the phone number and the referees' email addresses from the public version first.
- Anything written inside `<!-- -->` in a page file still ends up in the published page's source code, so do not park unpublished material there.
