# Regenerating the PDFs

These are the rendering scripts only. Their sources (`WALKTHROUGH.md` and
`DESIGN.md`) are not in this repository, so `build.sh` will not run here
as is.

    cd docs && ./build.sh

Produces `walkthrough.pdf` and `design-notes.pdf` alongside this file.

Requires `pandoc`, `texlive-xetex`, `lmodern`, `texlive-latex-extra`, and the
DejaVu fonts:

    sudo apt install pandoc texlive-xetex texlive-latex-extra lmodern fonts-dejavu

`prep.py` handles the two things that don't survive a straight markdown-to-PDF
conversion: the collapsible answers block, and glyphs missing from DejaVu Serif.
