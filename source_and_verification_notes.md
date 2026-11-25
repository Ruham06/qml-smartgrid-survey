# Source and metadata verification notes (2026-11-01)

Scope: **critical narrative survey with a structured evidence map**, not a systematic/PRISMA review. Search strings and access limits are logged separately. No new ML experiment, QPU execution, HIL replication, or utility trial was performed.

## Evidence reviewed directly

- Three complete user-provided review PDFs: Sahani et al. 2023 (ACM DOI 10.1145/3578366); Vigneshwaran et al. 2026 (Computer Science Review DOI 10.1016/j.cosrev.2026.100915); Ishfaq et al. 2026 (ICT Express DOI 10.1016/j.icte.2026.07.027).
- Accessible primary full-text HTML: Cheng et al. (2025), *Discover Applied Sciences*, DOI 10.1007/s42452-025-07506-z. Its Sec. 4.1 asserts a grid dataset but original UCI KDD Cup 1999 task documentation establishes simulated military-LAN connection provenance.
- Islam (2026) arXiv:2608.15617 v1 plus separately dated author `MODEL_CARD.md` (living source as inspected on 2026-11-01). The 0.905 -> 0.594 +/- 0.008 macro-F1 observation belongs to **tuned LightGBM**, not a QML score. Freeze a Git commit before submission.
- Said et al. (2024), IEEE Access 12, pp. 129858--129869, DOI 10.1109/ACCESS.2024.3441931: openly accessible full PDF via `https://inspirehep.net/files/5006c494a4a051df7cabcfd89cc6f1e5`, including Sec. VI, Fig. 3--8 and Tables 3--4. Authors implement Qiskit simulation on Intel i7; convergence/reward comparisons are not demonstrated QPU speedups.
- Said (2023), Energies 16(8), 3572, DOI 10.3390/en16083572: publisher-hosted full-text search excerpts (Sec. 4) show 2,950 records and 38 selected features from CIC-DDoS2019; whole document was not re-extracted and is conservatively `PA` in the ledger.

## Newly confirmed bibliography identities

- 2021 IEEE Cybermatics electricity-theft work: Lianting Xue, Long Cheng, Yuancheng Li, Ying Mao, pp. 204--208; confirmed IEEE Xplore document 9694239 plus 2021 conference proceedings table of contents/DBLP.
- 2026 Procedia Computer Science vol. 280 pp. 848--855 electricity-theft work: Anna Beatriz Charnaux, Bruno Bouchard, Kevin Bouchard; confirmed Elsevier abstract plus DBLP ANT/EDI40 conference bibliographic listing.
- Derler et al., `Modeling Cyber-Physical Systems`: final volume 100(1) issue **2012** per Berkeley authors' record, despite earlier 2011 online release.
- Cooper et al. (2023), Energies 16(18) 6678: DOI formatting corrected from an inherited accidental space.

## Provenance and limits

- Several primary IEEE/Elsevier papers have **publisher abstract only** access; `PA` rows in `supplement/evidence_ledger.csv` are not full verified methodology records.
- The source manuscript carried 125 bib entries; the targeted update adds eight (total **133**). Many inherited references remain `transcribed_from_source_manuscript_pending_independent_check` in `audit/bibliography_audit.csv`. No claim of all references independently verified.
- Relay HIL does not certify physical QPU inference, certified protection, or utility deployment. A report of precision/accuracy on generic CIC/KDD records does not demonstrate power-system control-task transfer.
- User supplied or generated artwork must be checked for accuracy and publication permissions. Captions are rendered below figures by LaTeX, not embedded as floating manuscript headings.

## Additional v3 checks on 2026-11-03

- Said (2023) inspected **full text** (Energies DOI 10.3390/en16083572; publicly mirrored complete paper): Section 3 least-squares/HHL quantum algorithm and Section 4 selected 2,950 CIC-DDoS2019 benign/SSDP records, 38 features, local Qiskit simulation. Original PA access coding replaced with FT.
- Blazakis et al. (2025) inspected **final full article** via TU Delft institutional PDF (IEEE Access 13, 61511--61525, DOI 10.1109/ACCESS.2025.3558143): Section III dataset and 75/15/10 allocation; reported net-metering F1 QML=0.976 versus XGBoost=0.978 in task-specific results; no general quantum-hardware speedup inferred. Original PA coding replaced with FT.
- Zhao TSG 8(4):1580--1590 final issue is 2017; DOI begins 2015 because of early online metadata. Buczak/Guven IEEE Communications Surveys & Tutorials 18(2):1153--1176 final year is 2016; DOI begins 2015.
- Islam numerical split effect belongs to arXiv preprint v1 at https://arxiv.org/abs/2608.15617v1; unpinned mutable repository revisions must not be merged into that version's estimates.
- Precise per-candidate sources and bounded judgments: `../supplement/evidence_ledger.csv` and `../supplement/criterion_appraisal.csv`; latest retrieval statuses: `search_log.csv`.
