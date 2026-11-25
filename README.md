# IEEE QML Smart-Grid Survey v3 — Original Figures Restored

**Source of manuscript, tables, citations and audits:** previously compiled evidence-revision v3 and the matching user-uploaded `QML_Survey_Evidence_Revised_v3(1).pdf` (identical to the existing v3 release PDF). The academic writing, 12 tables and evidence files are retained from v3. No new research claims or primary-study methods appraisals were added as part of this figure-only revision.

**What changed:** Ten original, user-approved colorful conceptual figure illustrations replace the ten newly vector-redrawn figures. Three mandatory originals remain: (1) QML taxonomy; (2) feature engineering and model training; (3) quantum encoding and Q-IDS model families. Only four figure captions were adjusted to match the legacy picture content. Figures are full-color PNGs, not claimed to be editable vector files. The figure number and caption are typeset below by IEEEtran, not baked onto the figure.

The Figure 5, 6 and 9 images use higher-resolution crops of the **same previously shared artwork** (not newly generated). Previous low-resolution figure files for those three are retained in `figures/source_legacy_png/`; Figure 9's cropped red bottom warning has been restored from the earlier original artwork. `audit/figure_manifest.csv` records original paths and what changed. Do not describe old PNG artwork as newly drawn SVG.

## Deliverables
- `Survey_Paper.pdf`: compiled IEEE two-column manuscript with restored original figures.
- `main.tex`, `references.bib`: LaTeX manuscript and IEEE-style bibliography.
- `tables/`: twelve LaTeX table files, unchanged from evidence-revision v3.
- `figures/`: original user-approved figures, including three mandatory illustrations.
- `audit/`, `supplement/`: the v3 search/selection/bibliography and criterion-based appraisal files. See the original v3 evidence limitations.
- `RESTORATION_NOTES.md`: figure mapping and paper-version comparison.

## Compile
Overleaf: upload folder/ZIP, open `main.tex`, use pdfLaTeX with Biber. For TeX Live:

```bash
pdflatex -interaction=nonstopmode -halt-on-error main.tex
biber main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

These are legacy raster diagrams. Printed image resolution and scientific figure rights should be checked before journal submission; retaining the original imagery is the user's explicit choice. The v3 paper remains a critical narrative survey rather than a systematic review; the full-text and reference-verification gaps in `audit/REMAINING_GAPS.md` remain open.

