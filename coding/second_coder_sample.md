# Second independent coding

Second coder: S. K. Mazumder (BRAC University).
The sample is 12 of the 37 empirical studies in `data/evidence_matrix.csv`, drawn at random with
`numpy.random.default_rng(20261217).choice(37, size=12, replace=False)` over the rows in file order.

| # | Study id in the matrix |
|---|---|
| 1 | Hammadia2025 |
| 2 | Xue2021 |
| 3 | Said2023 |
| 4 | Addo2025 |
| 5 | Zhou2023 |
| 6 | Cirillo2026 |
| 7 | Gillani2026 |
| 8 | Ciuonzo2026 |
| 9 | Barati2026_QuanoPMU |
| 10 | Yao2025_QGAN |
| 11 | Peng2025_VDAO |
| 12 | Jia2025_QCNN |

The second coder codes the eight fields (tree, budget, split, ablation, adv, lat, exec, outcome) from the
full texts, without seeing the first coder's matrix, using the codebook below. Agreement is then reported
as Cohen's kappa per field, and disagreements are resolved by discussion; the resolved codes replace the
first coder's where they differ.

## Codebook

| Field | Values | Code as present (1) when ... |
|---|---|---|
| Tree comparator | 1 / 0 | the study trains a random forest or gradient-boosting model and reports tuning its hyperparameters; an untuned forest or a single tree is 0 |
| Equal budget | 1 / 0 | the paper states the same tuning effort for quantum and classical models |
| Leakage-controlled split | 1 / 0 | the test set is held out by source file, scenario, user or time block, not random rows |
| Ablation | 1 / 0 | the quantum layer is removed or replaced by a matched classical surrogate, or components are switched off and re-evaluated |
| Adversarial | none / white-box / transfer / both | any attack on the detector itself, by how it was crafted |
| Latency | 1 / 0 | any measured detection or inference time is reported as a number |
| Execution | sim / noisy / qpu / qi | noiseless simulator; noisy simulator or fake backend; real quantum processor; quantum-inspired classical (strongest if several) |
| Outcome | Q / P / C / NB | against the strongest in-study classical model: quantum better, parity, classical better, no matched classical comparator |

Code only what the paper's own text, tables and figures report.

Status: in progress.
