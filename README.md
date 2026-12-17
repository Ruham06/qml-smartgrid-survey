# Quantum Machine Learning for Smart-Grid Intrusion Detection: A Critical Review

Supplementary material for the review by F. I. J. Farhad, M. M. Rashid and A. Shahidinejad
(School of Engineering and Technology, CQUniversity Australia).

## Contents

| Folder | What it holds |
|---|---|
| `paper/` | IEEE LaTeX source (`main.tex`, `refs.bib`, `main.bbl`), the evidence-map figure and the compiled PDF |
| `data/evidence_matrix.csv` | Coding of the 27 empirical studies against seven design safeguards (one row per study) |
| `data/evidence_ledger.md` | Per-paper extraction notes: task, data, model, comparators, split, results and validity threats, with section/page pointers |
| `search/` | Search strings, dates and record counts for Scopus and arXiv; raw arXiv API response |

## Coding scheme (`evidence_matrix.csv`)

| Column | Values |
|---|---|
| `tier` | A = smart-grid security; B = network/IoT/ICS intrusion detection |
| `data` | `simplant` power-system simulation; `testbed` recorded utility or testbed data; `synth` synthetic; `nids` generic network benchmark; `qdata` quantum-generated |
| `exec` | `sim` noiseless simulator; `noisy` noisy simulator or fake backend; `qpu` real quantum processor; `qi` quantum-inspired classical |
| `tree` | 1 if an in-study tuned random-forest or gradient-boosting comparator is reported |
| `budget` | 1 if an equal tuning budget is stated |
| `split` | 1 if the hold-out is by source file, scenario or time |
| `ablation` | 1 if the quantum layer is removed or replaced by a matched classical surrogate |
| `adv` | `none`, `wb` white-box, `both` white-box and transfer |
| `lat` | 1 if a latency or inference time is reported |
| `outcome` | vs strongest in-study classical comparator: `Q` quantum better, `P` parity, `C` classical better, `NB` no matched classical comparator |

A safeguard is coded 1 only if the paper's own text reports it.

## Build

```
cd paper
pdflatex main && bibtex main && pdflatex main && pdflatex main
```
