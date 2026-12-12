# GS/OS Consortium books

Technical manuals for the [GS/OS Consortium](https://gsosconsortium.org/) reader.

Each book is a directory with:

- `myst/` — page transcriptions
- `figures/` — cropped figures
- `assets/` — page scans and source PDF
- `meta.json` — hand-maintained book metadata
- `toc.json` — table of contents generated from the page transcriptions

Original Apple publications remain Apple’s copyright. This repository holds the Consortium’s transcriptions, figures, and scans used by the public reader.

## Book metadata

The directory name is the book’s stable ID in reader URLs. Store the plain-text
`title` in `meta.json`, with a separate numeric `volume` for multivolume works.
See [Volume 1 of the Apple IIGS Toolbox Reference](IIgs_Toolbox_1/meta.json).

Include `author`, `publisher`, `isbn` (a string), `firstPrinting` (`YYYY-MM`),
`copyrightYear` (a number), and `copyrightHolder` when known. The first printing
and copyright dates can differ. Omit fields that don't apply.
