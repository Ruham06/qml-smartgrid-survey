# Figure-restoration revision report (4 November 2026)

## Request and baseline
Retain the evidence-based edits, all academic prose, bibliography, 12 comparison tables and audit/supplement of the previously delivered v3 IEEE survey. Replace the ten newly vector-redrawn figures with the ten original colorful figures selected by the user. The new PDF is based on the original v3 LaTeX source matching the uploaded `QML_Survey_Evidence_Revised_v3(1).pdf`.

## Actual change
- Returned to original colorful raster figures in `figures/`. Three required originals are `04_qml_taxonomy_REQUIRED.png`, `05_feature_engineering_REQUIRED.png`, and `06_quantum_encoding_REQUIRED.png`.
- The feature-engineering and quantum-encoding pictures are crops of the **same original artwork** from earlier supplied high-resolution images, not newly drawn images. Their prior low-resolution copies are in `figures/source_legacy_png/`.
- The original leakage-resistant benchmarking figure was cropped from its higher-resolution previous image to show the complete bottom red caution band that had been accidentally clipped in the old project.
- LaTeX references to ten vector PDFs were changed to the original PNG artwork; four figure-only captions were adjusted for scientific accuracy and to match what each old drawing depicts. No external title or figure number is baked onto the figures.
- A small float-space and figure-size adjustment eliminated the prior 17-point `Overfull \vbox` warning on the all-float page without touching the findings or tables.

## Evidence revision preserved from v3
- Said (2023) HHL/linear-system QSVM differentiated from fidelity-kernel QSVM; generic CIC-DDoS2019 provenance and simulator limits retained.
- Blazakis (2025) OEDI/Ausgrid assessment, 75/15/10 split and reported net-metering F1 QML 0.976 versus XGBoost 0.978 retained.
- Cheng (2025) generic KDD Cup 1999 provenance correction, Islam (2026) split-sensitivity caveat, primary study access and uncertainty coding retained.
- 11 selected study records, 88 criterion appraisals, 12 LaTeX tables, and existing bibliography unchanged.

## Intentionally not claimed
The original PNG illustrations are **not editable vector PDFs**. They were not created anew or experimentally validated in this revision. Existing limitations on verification of abstracts-only primary papers, contextual bibliography and quantum-hardware/field deployment remain open. Original figure permissions and technical artwork should be author-reviewed before submission.

## Verification
See `audit/FINAL_VERIFICATION.json`, `audit/figure_manifest.csv`, and `RESTORATION_NOTES.md` for exact source mapping and reproducible counts. The original v3 vector rebuild report is retained only as **historical** `audit/PREVIOUS_v3_VECTOR_REVISION_REPORT.md` and does not describe the current artwork.
