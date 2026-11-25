# Evidence-based revision report - 3 November 2026

## Revision baseline and reproducibility
Original reviewed v2 is preserved outside this folder in `QML_Smart_Grid_IEEE_Survey_v2`; this folder is an independently editable v3 copy. No experiments were performed, and no PRISMA coverage or hidden full-text was claimed. The 1 November search log remains with a dated targeted extension on 3 November. Full-text status rose from 3/11 to 5/11 after inspecting Said (2023) and Blazakis (2025).

## Substantive findings and boundaries
1. Said (2023) uses an HHL/linear-system-oriented least-squares QSVM on selected CIC-DDoS2019 traffic. Its source data are generic network traces, not live grid communications, and local Qiskit simulation is not QPU timing.
2. Blazakis et al. (2025) use distinct consumption and net-metering inputs and a reported 75/15/10 partition. The paper's net-metering F1 is QML 0.976 vs classical XGBoost 0.978, so blanket QML superiority is false for this single metric/comparator. Customer-disjoint transfer and real theft prevalence remain unresolved.
3. Huang (2026) represents power-state FDIA and weighted kernel alignment, but full methods were unavailable: matched classical-kernel and execution-cost claims remain unassessed.
4. Hammadia/Saber relay papers report engineering-targeted false-trip/HIL validation, but consulted records alone cannot prove independent protection dependability or actual QPU execution.
5. Cheng optimizer uses KDD Cup 1999 generic network data, despite its grid framing. Islam's August 2026 arXiv v1 classical LightGBM split example is not a quantum score.

## Figure reconstruction
Ten NEW SVG source diagrams contain editable text/path shapes/arrows and have corresponding genuine vector PDFs converted by Inkscape. No legacy PNG is called by `main.tex`. Three mandatory roles are preserved: taxonomy (04), feature engineering (05), encoding and Q-IDS (06). Figures have no baked-in Figure number or manuscript caption. The old clipped benchmarking panel has been independently redrawn.

## Exact reviewer checklist
See `audit/REVIEWER_CHECKLIST.csv` for each issue status and location.

## Remaining limits
Six source-specific primary papers remain abstract/metadata access; 110+ inherited contextual bibliography entries require independent DOI/publisher checking; no pinned GitHub model-card commit, no author identity/target journal and no prospective experiments/utility deployment. Full-text acquisition, further source-audit and appropriate publication permissions remain pre-submission work, not silently completed.
