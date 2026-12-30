# Quantum Machine Learning for Smart-Grid Intrusion Detection: A Critical Review

Supplementary material for the review by F. I. J. Farhad, A. Shahidinejad, M. M. Rashid
(School of Engineering and Technology, CQUniversity Australia) and S. K. Mazumder (BRAC University).

## Contents

| Folder | What it holds |
|---|---|
| `paper/` | IEEE LaTeX source (`main.tex`, `refs.bib`), the evidence-map figure and the compiled PDF |
| `search/` | Search strings, dates and record counts for Scopus (404 records) and arXiv (14 records), 17 Dec 2026; raw arXiv API response |
| `screening/screening_decisions.csv` | Title/abstract decision for each of the 413 unique records: decision, reason, short note and a short supporting phrase. Bibliographic fields only; the Scopus export itself is not redistributed |
| `screening/screening_criteria.md` | The inclusion and exclusion rules applied at screening, with the rules for hard cases |
| `screening/fulltext_candidates.csv` | The 41 records that went to full-text stage (30 eligible, 11 unclear) and whether each was already in the corpus |
| `data/evidence_matrix.csv` | Coding of the 37 empirical studies against seven design safeguards (one row per study) |
| `data/tierA_design_table.csv` | Full version of Table III: data and split with sample sizes, quantum model and execution, strongest classical comparator, reported figures and main threat for the 24 Tier A studies |
| `data/evidence_ledger.md`, `data/evidence_ledger_addendum.md` | Per-paper extraction notes: task, data, model, comparators, split, results and validity threats |

## Selection in numbers

Databases: 418 records, 5 duplicates, 413 screened, 372 excluded, 30 eligible (10 already in the corpus),
8 not retrieved, 12 assessed, 2 excluded, 10 new included; 11 unclear records not assessed.
Other methods: 52 reports sought, 12 not retrieved, 40 eligible (10 also found in the databases).
Included: 50 works (Tier A 24, Tier B 13, Tier C 10, reviews 3).

## Coding scheme (`evidence_matrix.csv`)

| Column | Values |
|---|---|
| `tier` | A = smart-grid security; B = network/IoT/ICS intrusion detection |
| `data` | `simplant` power-system simulation; `testbed` recorded utility, protocol or testbed data; `synth` synthetic; `nids` generic network or IIoT benchmark; `qdata` quantum-generated |
| `exec` | `sim` noiseless simulator; `noisy` noisy simulator or fake backend; `qpu` real quantum processor; `qi` quantum-inspired classical |
| `tree` | 1 if an in-study tuned random-forest or gradient-boosting comparator is reported |
| `budget` | 1 if an equal tuning budget is stated |
| `split` | 1 if the hold-out is by source file, scenario or time |
| `ablation` | 1 if the quantum layer is removed or replaced by a matched classical surrogate, or components are ablated |
| `adv` | `none`, `wb` white-box, `both` white-box and transfer |
| `lat` | 1 if a latency or inference time is reported |
| `outcome` | vs strongest in-study classical comparator: `Q` quantum better, `P` parity, `C` classical better, `NB` no matched classical comparator |

A safeguard is coded 1 only if the paper's own text reports it.

## Build

```
cd paper
pdflatex main && bibtex main && pdflatex main && pdflatex main
```
