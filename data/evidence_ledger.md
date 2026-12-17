# Extraction ledger (full-text verified)
Fields: ID | Tier | Task / data (G=grid-native, M=grid-framed generic) | Quantum role; qubits; backend | Split | Baselines & tuning | Key result (with location) | Critical notes

## 06 Blazakis 2025, IEEE Access 13 (DOI 10.1109/ACCESS.2025.3558143) — Tier A, FT
- Task/data: electricity theft, (a) consumption domain: OEDI data, multiclass PT6/PT8 synthetic theft scenarios; (b) net-metering: 31 Ausgrid customers + irradiance/temperature, synthetic attacks (Attacks #1..). G (real load, synthetic attacks).
- Quantum: FH-QVC-DRC hybrid (classical dense layers -> 10-qubit data-reuploading VQC, 3 blocks; angle embedding); PennyLane simulator; qubits limited to 16 by run-time.
- Split: 75/15/10 train/val/test (random; no customer-disjoint statement).
- Baselines: LSTM, CatBoost, XGBoost, LightGBM; hyperparameters "trial-and-error" for all (no equal budget).
- Results (Table 9, p.11, verified from rendered table): net-metering Stage 3 — QML Acc 0.977, F1 0.976, AUC 0.983; XGBoost Acc 0.973, F1 0.978, AUC 0.960; LightGBM F1 0.975; CatBoost F1 0.972. Consumption PT6: QML Acc 0.87, F1 0.86 (Table 5).
- Notes: differences in F1 within ~0.006; no seeds/variance, no CI; trial-and-error tuning; authors concede "performance difference ... may appear marginal" and motivate QML by future hardware. Simulator only.

## 07 Said 2023, Energies 16:3572 — Tier A, FT
- Task/data: DDoS on "smart micro-grid", but data = 2,950 benign + SSDP-DDoS records, 38 features, from CIC-DDoS2019 (generic) → M.
- Quantum: HHL-based least-squares QSVM; Qiskit simulator (Python).
- Split: train/test, ratio not clearly reported.
- Baseline: classical SVM only.
- Result: QSVM vs SVM similar accuracy/precision/recall (Figs. 1–2); claims 93% saving in calculation time (Fig. 3).
- Notes: runtime "saving" measured on a classical simulator of HHL — not a meaningful quantum speedup claim; HHL has strict conditions (sparsity, condition number, state loading/readout) not addressed; single weak baseline; no grid traffic.

## 08 Said, Bagaa, Oukaira, Lakhssassi 2024, IEEE Access 12:129858 — Tier A, FT
- Task/data: DDoS mitigation/detection in "smart grid"; CICIDS/CIC-DDoS 2019 records → M.
- Quantum: Quantum Entropy Q-Learning (QEQ), HHL-based; Qiskit simulator on Intel i7-8700, 16 GB (Sec. VI).
- Baselines: classical Q-learning (QL) and entropy Q-learning (EQ); also compared with authors' QSVM [Said 2023].
- Results: QEQ reaches true Q-value in ~100 episodes vs ~700 for EQ (Fig. 4); Table 4 reports QEQ improves Acc/Prec/Rec/F1 over QL by 62%, 58%, 81.6%, 62% (relative); Fig. 7 "close to 100%".
- Notes: baselines are weak tabular RL agents, no tuned supervised detector (RF/GBM); metrics shown as normalized averages; no split/test protocol detail; simulation only; same author/data family as 07.

## 11 Islam et al. 2026, arXiv 2608.15617 v1 (preprint) — Tier A, FT
- Task/data: binary attack detection on MSU/ORNL power-system attack dataset (PMU, relay, control-panel, Snort features; HIL testbed; 15 source files of near-duplicate rows) → G. Replications on gas-pipeline ICS data and two simulated transmission grids with FDIA.
- Quantum: simulated quantum-kernel SVM (QSVM) and VQC; 8-dimension detectors; 2,000-row cap for kernels.
- Baselines: six tuned classical models (incl. LightGBM, XGBoost, RBF-SVM, MLP); equal budget 50 tuning trials; classical retrained over 10 seeds; positive control where labels favour quantum.
- Results: row-level split inflates tuned LightGBM macro-F1 0.905 → 0.594 on whole-file hold-out (+0.31); on held-out files at matched dimensionality tuned XGBoost and tuned QSVM exceed stratified-random floor (~0.50) by only +0.032 and +0.023; difference changes sign on 7/20 partitions. Under row split no QSVM/VQC advantage. White-box attack cuts QSVM retention to 0.023 (macro-F1 0.56→0.01) vs 0.917 under transferred attack. "No quantum model we ran is more accurate or consistently more robust" on any dataset.
- Notes: strongest methodological paper in Tier A; preprint, not peer reviewed; seven-item evaluation checklist (Fig. 1) — adopt in review.

## 13 QUPID (partitioned QNN), arXiv 2601.11500 (cited elsewhere as IEEE Trans. Smart Grid) — Tier A, FT
- Task/data: 6-class anomaly/attack classification on the ORNL/MSU ICS power-system dataset (same family as #11): 15 scenarios, 2 generators, 4 relays/IEDs, PMU + snort + control logs; 119 features after removing zero-variance and ID features → G.
- Quantum: partitioned QNN; four 5-qubit circuits (20 qubits), amplitude embedding of complex PMU values, 3 layers RY/RZ + circular CNOT; PennyLane simulator; depolarizing noise simulated; R-QUPID adds differential privacy.
- Split: 70/30 per scenario (row-level, no file/scenario hold-out described).
- Baselines: MLP, InceptionNet, MTL-LSTM, FT-Transformer, hybrid HQ-DNN. No tree ensembles (RF/GBM). Hyperparameter tuning of baselines not described as matched.
- Results: QUPID best on "majority of scenarios (at least 8 of 15)"; FT-Transformer beats it in some; FGSM/PGD robustness curves (Fig. 3).
- Notes: CRITICAL cross-study contrast with #11: same dataset family, #11 shows row-level splits inflate macro-F1 by ~0.31 and tuned trees are strongest; QUPID uses row-level 70/30 and omits tree baselines → its advantage is not established under leakage-controlled evaluation. Adversarial attacks are white-box FGSM/PGD on simulator.

## 18 Addo, Kabeya, Ojo 2025, Energies 18(20):5418 — Federated QML (FQML) — Tier A, FT
- Task/data: anomaly/attack detection in multi-agent energy systems; SYNTHETIC dataset (voltage, frequency, load + labelled attacks), authors acknowledge need for IEEE 39/118-bus public data (Sec. 6.2) → G-framed but synthetic.
- Quantum: 8-qubit VQC per agent, amplitude encoding, 10 layers (240 params), Qiskit Aer statevector simulator (noiseless); federated with trimmed-mean + DP.
- Baselines: classical federated and centralized models with "same qubit count, depth, optimizer and splits".
- Results: accuracy ≥96.3%, 28.6% lower communication overhead vs classical FL; robustness under perturbations.
- Notes: synthetic data, noiseless simulator; evidence = feasibility only.

## 19 Nader, Dubois, Kundur 2023, Front. Energy Res. 11:1061602 — Tier A (conceptual), FT
- Task: anomaly detection on hypothetical QUANTUM data arising in future smart-grid quantum infrastructure (evolution of noisy finite Fourier series) — not classical telemetry.
- Argument: literature points to QML utility mainly for quantum data; for classical grid data (TCP/IP packets, telemetry) the data-loading cost can remove apparent speedups (cites Tang 2019 dequantization).
- Result: on generated datasets constructed to exhibit quantum advantage, QML accuracy advantage >25 percentage points (Sec. 7); authors note literature that "rigs" datasets (Sec. 6).
- Notes: valuable as a boundary statement — advantage shown only on purpose-built quantum data, i.e., supports the review's claim that classical grid telemetry is the wrong place to expect advantage. Same Toronto group (Kundur) as #1/#2.

## 20 Zhou & Zhang 2023, IEEE TPWRS 38(1) (arXiv 2104.04855) — Tier A-adjacent (grid QML, not security), FT
- Task: transient stability assessment (TSA); SMIB, two-area, NPCC test systems (simulated) → G (not IDS).
- Quantum: qTSA low-depth QNN, e.g. 2 qubits × 6 layers; Qiskit/PennyLane; ibmq_qasm_simulator AND real IBM device ibmq_boeblingen (20 qubits) — one of few real-hardware runs (Table 2).
- Baselines: SVM, DNN (Table 1).
- Results (Table 1, TEST set): SMIB acc qTSA 0.9810 vs DNN 0.9865, SVM 0.9510; Two-area qTSA 0.9860 vs SVM 0.9900, DNN 0.9850; NPCC qTSA 0.9530 vs DNN 0.9560, SVM 0.9470. Real device had "little effect" on accuracy vs simulator (Sec. on noisy device).
- Notes: tiny circuits (2–3 qubits) → classically trivial to simulate; DNN matches or beats qTSA on test sets in 2/3 systems; abstract claims ("renders the intractable TSA straightforward") exceed evidence. Useful as rare real-QPU grid example.

## 21 QSTAformer (quantum-enhanced Transformer for short-term voltage stability assessment), arXiv 2512.09936 — Tier A-adjacent, FT
- Task: STVSA on IEEE 39-bus simulations (stability, not intrusion) + adversarial attacks on the assessor → G.
- Quantum: 8-qubit PQC replaces self-attention in last layer; PennyLane default NOISELESS backend; qubit sweeps 4–10.
- Baselines: classical Transformer, QLSTM and others (Fig. 6).
- Results: clean acc 0.9985 (F1 0.9979, AUC 0.9972); accuracy changes across qubit counts are tiny (0.9965–0.9990) i.e. near ceiling. WITHOUT adversarial training the model collapses under white-box MI-FGSM/PGD and drops to ~20% under C&W gray-box (Fig. 11); robustness comes from adversarial training (clean 99.91%, robustness drop 4.48%, Table ablation).
- Notes: speculative claims (quantum "double gain", Ω(T^2)→Ω(T)) not measured; ceiling effects; supports review point that quantum layers do not confer inherent robustness — training procedure does.

## 22 Kukliansky, Orescanin, Bollmann, Huffmire 2024, IEEE TQE 5:3100611 — Tier B, FT
- Task/data: binary NIDS on NF-UNSW-NB15 NetFlow (generic network); balanced 144,812-sample subset; 15/85 test/train split (random_state=1).
- Quantum: QNN, one qubit per feature, angle encoding with quantized look-up; TensorFlow-Quantum; real QPU via Amazon Braket: IonQ Harmony (poor results) then Aria-1; 6-layer net could not run on Aria-1 → 2-layer architecture on 776 balanced test samples (3.5% of test set), 1000 shots.
- Results: Aria-1 F1 ≈ 0.86 (Table 6); prior hardware work 0.838 on 100 samples; introduces "certainty factor" for noise susceptibility.
- Baselines: compares with literature (e.g., Extra Trees F1 0.85; SVM vs QSVM 0.93 vs 0.92 on NSL-KDD with 150 samples) — not a matched in-study classical baseline.
- Notes: one of very few real-QPU IDS runs; demonstrates hardware limits (depth reduction forced, small test subsets); generic network data.

## 23 Cirillo, Esposito, Seo 2026, Quantum Mach. Intell. 8:27 — Tier B, FT
- Task/data: NIDS on ToN_IoT and NSL-KDD (generic).
- Quantum: Pegasos-QSVC, VQC, HQNN; IBM noiseless and noisy simulators (fake backends); F1 vs circuit complexity (CNOT count); entanglement and noise effects.
- Baselines: SVM, XGBoost, Random Forest, NN across feature counts (Table 19, Sec. 7).
- Results: best quantum Pegasos-QSVC 94.60% acc, F1 94.13%; noisy runs lower; classical XGBoost reaches 99.1% accuracy (higher peak); Pegasos-QSVC 95.35% with only 4 features where classical models at 4 features were lower.
- Notes: honest framing ("does not aim to demonstrate quantum advantage"); also flags Said 2023's 99.94% accuracy as "unusually high" (Sec. 2). Low-dimensional advantage claim compares at fixed tiny feature count — a capacity-restricted comparison.

## 25 Abreu, Rothenberg, Abelém 2024, IEEE ISCC (arXiv 2410.16308) — QML-IDS — Tier B, FT
- Task/data: binary and multiclass attack detection on UNSW-NB15, CICIDS17, CICIoT2023 (generic).
- Quantum: VQC, QSVM, QCNN in Qiskit; four feature maps; run on QASM simulator AND real IBM backends (Kyoto, Osaka, Brisbane) (Tables II–III).
- Baselines: SVM, CNN, RF (scikit-learn/TensorFlow); tuning not described.
- Results: Table IV binary F1 e.g. UNSW-NB15 VQC 88.10%, QSVM 87.90%, QCNN 87.32%; CICIDS17 ~94–96%; authors claim QML "competitive or superior"; large variation across real backends.
- Notes: sample sizes/splits not stated; no variance; claims of "quantum utility" outrun evidence; useful as multi-backend hardware datapoint.

## 27 Gouveia & Correia 2020, IEEE NCA — Tier B, FT
- Task: unsupervised/quantum-assisted NIDS (quantum autoencoder-style dimensionality reduction + classifier) on NSL-KDD and UNSW datasets; IBM QX in SIMULATION mode.
- Result: accuracy "rivaling the best conventional SVM results", dataset-dependent.
- Notes: earliest QML-NIDS; small-scale; simulation only.

## 28 QATNet 2026, IEEE TQE (DOI 10.1109/TQE.2026.3674396) — Tier B, FT
- Task/data: flow-based IDS for SDN controllers; OD-IDS2022 and CIC-IDS2018 (generic).
- Quantum: PCA → amplitude encoding → shallow VQC (Q ≤ 6 qubits) → TabNet head; noise simulation with IBM FakeNairobi/FakeJakarta; three seeds.
- Baselines: PCA+TabNet, PCA+amplitude+TabNet (no VQC) ablation, and classical ensembles evaluated on the SAME amplitude-encoded features.
- Results: outperforms PCA–TabNet and amplitude-only baselines in accuracy/macro-F1/AUC; end-to-end latency 0.71 ms/sample (simulated; TabNet head 0.007–0.009 ms); <5% macro-F1 degradation under simulated noise; calibration (ECE) reported.
- Notes: includes a quantum-layer ablation (good practice) and latency; but ensembles restricted to amplitude-encoded (compressed) features → not an equal-information comparison; latency is simulator-side, not QPU.

## 30 Gillani, Baig, Shah, Ali 2026, "How quantum is the advantage?", arXiv 2608.18155 v1 (preprint) — Tier B, FT
- Task/data: NIDS on NSL-KDD, UNSW-NB15, CICIDS2017, NF-ToN-IoT-v2 under one leakage-controlled protocol; equal-budget feature view; calibration and operating-point metrics; significance testing (BH-FDR); simulated noise sweep.
- Quantum: hybrid VQC and quantum-kernel SVM; "quantum-attribution audit" with parameter-matched classical controls, random-feature kernel surrogate, regularisation sweep.
- Results: tuned RF/XGBoost match or exceed quantum models on aggregate detection on every dataset; audit attributes apparent gains to classical preprocessing and regularisation. Two survivors in v1: QSVM out-ranks random-feature-kernel surrogate on AUPRC/ROC-AUC; 4-qubit hybrid beats best classical at 1% FPR on distribution-shifted NSL-KDD. Random CV overstates novel-attack detection by ~20 F1 points.
- Notes: the authors' repository README (github.com/Orqly-AI/quantum-ids-benchmark) later reports the QSVM survivor was an artefact of the classical baseline's bandwidth tuning — cite v1 with this caveat. Preprint.

## 32 "An empirical evaluation of quantum kernel stability in NIDS", arXiv 2611.12219 (preprint) — Tier B, FT
- Task/data: NSL-KDD and ToN-IoT; identical preprocessing, PCA features (7 components), splits and classical baselines.
- Quantum: Pegasos-QSVC; 56 runs on exact noiseless statevector + three noise-simulated superconducting backends.
- Results: XGBoost 98.94% (NSL-KDD) and 99.41% (ToN-IoT) vs Pegasos-QSVC 91.80% and 82.98% (gaps 7.14 and 16.42 pp); classical SVM on the same 7 PCs still beats QSVC by 5.57 and 12.52 pp. Eight runs collapsed to degenerate classifiers (4 recall-collapse, 4 trivial-positive), two of them on the NOISELESS backend; Gram matrices low effective rank and ill-conditioned even without noise.
- Notes: direct empirical illustration of kernel concentration (#44) — failure is not only due to hardware noise; recommends worst-run, seed-level and degeneracy reporting.

## 33 Kaabouch et al. 2026, "Benchmarking classical and quantum ML for IDS across multiple datasets" (conference; arXiv 2610.33119) — Tier B, FT
- Task/data: NSL-KDD, UNSW-NB15, MQTTEEB-D2025; unified pipeline (scaling, imbalance, PCA, RF-importance vs quantum-aware QKA-MI feature selection).
- Models: SVM, RF, QSVM, Pegasos-QSVM; four feature maps (Pauli, ZZ, Z, hybrid).
- Results: classical stable across datasets (e.g., UNSW-NB15 RF ~0.996, "classical-dominant"); quantum models depend strongly on feature representation and kernel alignment; QKA-MI helps quantum models on cleaner data; best quantum ~0.94 on NSL-KDD.
- Notes: November 2026 CORRECTION NOTE in the PDF: post-publication re-analysis found DATA LEAKAGE and implementation differences that change several results (most strongly MQTTEEB-D2025 and UNSW-NB15). Concrete example of leakage in published QML-IDS work.

## 34 Bhatnagar, Innan, Jothi, Shafique 2026, Meta-Quantum Ensemble (MQE), arXiv 2605.28879 (preprint) — Tier B, FT
- Task/data: IDS on TON_IoT and CICIDS2017; PCA to 13 qubits; angle encoding.
- Quantum: QSVM + QNN fused by a Random Forest meta-learner; PennyLane lightning.qubit simulator; simulated noise.
- Results: improves selected metrics, low-FPR TPR (TPR@0.1%/1% FPR) and reliability over STANDALONE QUANTUM learners; best F1 99.43%.
- Notes: main comparison is against weaker quantum learners; the classical RF meta-learner does the fusion — contribution of quantum branches vs a classical ensemble on the same features is not isolated. Good that low-FPR operating points and calibration are reported.

## 36 "Network attack traffic detection with hybrid quantum-enhanced CNN" (QCNN), arXiv 2504.20436 — Tier B, FT
- Task/data: malicious traffic detection incl. UNSEEN attack types and new data sources (CICIDS-family traffic).
- Quantum: hybrid QCNN variants (different embeddings, layer positions), ~4-qubit circuits, simulated.
- Baseline: classical CNN only.
- Results: QCNN reported better accuracy, generalization and robustness than classical CNN on unseen attacks; authors note parameter initialization strongly affects convergence.
- Notes: single classical family as comparator; no tree ensembles or matched-capacity control → attribution to quantum unclear.

## 37 Ciuonzo, Guarino, Nascita, Pescapè, Spadari 2026, "Operationalizing QML for IoT NIDS", arXiv 2611.32314 — Tier B, FT
- Task/data: binary and multiclass misuse detection on three recent IoT datasets.
- Design: hybrid quantum–classical NIDS vs classical DL baseline across five operational conditions: data scarcity, cross-domain transfer, temporal constraints (limited packet visibility), multiple noisy backends, calibration.
- Results: DL generally outperforms QML under ideal and noisy conditions; QML competitive under data scarcity and domain shift; can outperform DL under temporal constraints.
- Notes: model example of operationally framed evaluation (closest to review's deployment criteria); classical comparator is DL, not tuned trees.

## 39 "Anomaly detection for real-world cyber-physical security using quantum hybrid SVMs", arXiv 2409.04935 — Tier B (CPS/ICS), FT
- Task/data: HAI 20.07 ICS dataset (HIL steam-turbine/hydropower testbed) — closest non-grid CPS analogue.
- Quantum: fidelity quantum kernel SVM, 8 qubits, 16 features; strong preprocessing; simulated.
- Results: F1 0.86, accuracy 87%; "14% increase in accuracy from similar classical SVMs" (classical SVM ~73%); "performing equally to existing work".
- Notes: classical comparator is an SVM at matched feature/qubit counts only; matches (does not exceed) existing classical AD work on HAI.

## 40 West, Erfani, Leckie, Sevior, Hollenberg, Usman 2023, "Benchmarking adversarially robust QML at scale" (arXiv 2211.12681; Phys. Rev. Research) — Tier C, FT
- Data: images (MNIST, FMNIST, CIFAR, CelebA) — not security telemetry.
- Finding: adversarial attacks crafted on classical networks transfer poorly to QVCs, whereas attacks crafted on QVCs transfer well to classical networks; QVC perturbations are semantically meaningful; adversarial training assessed for deep QVCs.
- Use in review: the evidence for "quantum robustness" is robustness to TRANSFERRED attacks; #11 shows the same pattern on grid data (QSVM retains 0.917 under transferred attack but 0.023 under its own white-box attack) → transfer-only robustness is not robustness.

## Tier C theory (FT, key verified statements)
- 41 Havlíček et al. 2019 Nature 567:209 — quantum variational classifier and quantum kernel estimator; implemented on a 5-transmon superconducting processor using only two qubits; advantage requires feature maps hard to estimate classically (not shown for real data).
- 42 McClean et al. 2018 Nat. Commun. 9:4812 — barren plateaus: for random PQCs forming 2-designs, gradient variance vanishes exponentially in qubit number.
- 43 Huang et al. 2021 Nat. Commun. 12:2631 — "power of data": classical learners given data can predict functions hard to compute classically; geometric difference test to decide if a quantum kernel can beat optimised classical models; projected quantum kernels; experiments up to 30 qubits.
- 44 Thanasilp et al. 2024 Nat. Commun. 15:5200 — exponential concentration of quantum kernel values from expressive embeddings, global measurements, entanglement and noise; requires exponentially many shots; kernel-alignment-trained embeddings also susceptible.
- 45 Bowles, Ahmed, Schuld 2024 arXiv 2403.07059 — 12 QML models, 6 tasks, 160 datasets: out-of-the-box classical models outperform the quantum classifiers; removing entanglement often gives as good or better performance; ~40% of arXiv QML abstracts with "outperform" claim quantum beats classical.
- 46 Cerezo et al. 2021 Nat. Rev. Phys. 3:625 — VQA review: trainability, noise, efficiency challenges.
- 47 Pérez-Salinas et al. 2020 Quantum 4:226 — data re-uploading; single qubit universal classifier with repeated encoding (qubits vs depth trade-off). Used by #06.
- 48 Kübler, Buchholz, Schölkopf 2021 NeurIPS — quantum kernels give advantage only if problem knowledge (inductive bias) is encoded that classical models cannot efficiently encode; kernel evaluation may need exponentially many measurements.
- 49 Schuld & Killoran 2019 PRL 122:040504 — encoding as feature map into Hilbert space; kernel view of quantum classifiers.

## 09 Charnaux, Bouchard, Bouchard 2026, Procedia Comput. Sci. 280:848 — Tier A, FT
- Task/data: electricity-theft classification; OEDI synthetic/anonymised consumption extended from Blazakis (#06) with two new synthetic theft types T7, T8 (40,000 sampled normal rows) → G (synthetic thefts).
- Quantum: hybrid quantum–classical model in PennyLane (simulated).
- Compute: ~168 h training on i7 + RTX 3060 Ti workstation; moved to Calcul Québec HPC (Narval; Rorqual H100 node, ~5 days).
- Results: ~90% accuracy (epoch 208/249); extended model overall 89.95% (normal 94.40%, theft 85.52%), vs 87% in original study.
- Notes: authors state classical ML "remain fast and reliable", hybrid "competitive"; compute cost of SIMULATING circuits is the dominant practical cost — relevant to resource-accounting argument.

## 10 Cheng, Wang, Zhao, Hu 2025, Discover Appl. Sci. 7:837 — Tier A (grid-framed), FT
- Task/data: "smart grid intrusion detection" but Sec. 4.1 (pp. 21–22) states dataset = KDD Cup 1999 described as "power grid intrusion detection dataset ... operating states of the power grid, sensor data" with DoS/R2L/U2R/Probe → M (provenance mislabelled; KDD Cup 99 is DARPA simulated military-LAN TCP data).
- Method: quantum-INSPIRED beetle swarm optimisation tuning an ELM (QBOA-ELM) — classical computation; PCA; 10-fold CV.
- Baselines: BOA-ELM, SVM, DT.
- Results: acc 97.5%, F1 0.972 vs BOA-ELM 94.3%, SVM 91.7%, DT 89.5%; training 120 s vs 180 s / 300 s.
- Notes: provenance error + no quantum hardware or circuits + weak/untuned baselines; KDD99 known redundancy (NSL-KDD rationale).

## 38 Kadi, Selamnia, Abou El Houda, Moudoud, Brik, Khoukhi 2025, IEEE OJCOMS 6:1129 — Tier B, FT
- Task/data: NIDS on CICIoT2023 (flow-based) and Edge-IIoT (packet-based).
- Quantum: hybrid model comparing Amplitude, Angle, IQP, QAOA embeddings, "basic" vs "strongly" entangling; feature reduction via XGBoost and ANOVA to limit qubits.
- Results: encoding choice is decisive for accuracy and resource cost; flow-based data more effective than packet-based under qubit limits (Fig. 10).
- Notes: supports review's encoding/representation argument; feature selection with a classical model (XGBoost) before encoding means classical preprocessing shapes the quantum input — attribution caveat.

## 01 Saber, Jafari, Kassouf, Kundur 2026, IEEE TII 22(7):6140 — Tier A, FT (verified)
- Task/data: false-tripping FDIA vs genuine faults at transformer differential relays (DR); 7,464 fault + 7,464 FDIA cases generated on OPAL-RT OP5600; 20-ms current windows → G (simulated plant).
- Quantum: "QuanCon" quantum-convolutional layer, W = 4 qubits, L = 1, FIXED non-trainable parameters, inserted at input of six DL backbones; PennyLane simulation.
- Split: 80% of faults and 80% of FDIAs for training (random, class-wise).
- Baselines: same six backbones with vs without QuanCon (no added trainable params) — an ablation, but no classical fixed nonlinear feature map (e.g., random Fourier features) of equal structure.
- Results: MLP acc 0.67 → 0.936, FDIA detection rate 0.75 → 0.871, fault recall 0.589 → ~1.0 (Table II); another backbone acc 0.915 → 0.984; offline detection time 22.5–23.7 ms (QeDL) vs 0.02–1.08 ms classical on Apple M4 Pro (Table III); online HIL end-to-end detection 0.1632 ± 0.0345 s (min 0.0694 s) on i9 + RTX 4060, IEC 61850-9-2 SV at 4800 samples/s.
- Notes: weak MLP baseline (0.67); fixed 4-qubit circuit is a small deterministic nonlinear map that is classically cheap → attribution to "quantum" unclear; offline latency close to the 25–33 ms window authors cite; online 163 ms exceeds it, which authors justify by redefining role as POST-TRIP diagnostic (Sec. on practical deployment). HIL ≠ QPU.

## 02 Hammadia, Saber, Kundur 2025, IEEE IAS Annual Meeting — Tier A, FT (verified)
- Task/data: FDIA vs faults on transformer differential relay; IEEE 24-bus; simulated faults and attacks; OPAL-RT OP5600 HIL for online test → G.
- Quantum: QVC per fault type (PCA-reduced inputs, angle encoding, L repetitions), PennyLane simulated on 11th-gen i7; ensembles of up to 5 QVCs with L chosen from {3,...,50}.
- Training set deliberately unbalanced (more faults), validation/test balanced.
- Baselines: LSTM (hidden size 4), FNN (two FC layers, hidden 4), CNN (single 2×2 conv); batch 20, 5 epochs (Sec. IV).
- Results (Table I): QVC accuracy 94.58% vs FNN 92.01%, LSTM 83.19%; unforeseen fault/FDIA types 80.72% (Table II); HIL inference 0.115 ± 0.024 s; tripping delay 0.04 s used.
- Notes: very small, briefly trained classical baselines vs extensively searched quantum ensembles → unequal tuning budget; simulator only; same group as #01 and #19.

## Xue, Zhang, Ma, Liu 2021 (QuClassi for electricity theft; IEEE conf.) — Tier A, FT
- Data: SGCC (42,372 users, 1,035 days) but uses only 342 training + 40 validation users (balanced 171/171, 20/20) with 64 days → 6 qubits via amplitude-style encoding (log2 64); missing-value tuples discarded.
- Quantum: QuClassi on Qiskit simulator (GPU-trained).
- Results: reports accuracy rising with epochs; validation accuracy "above" thresholds (Fig.), no classical baseline on the same subset.
- Notes: feasibility study; <1% of SGCC users; no baseline → cannot support any comparative claim.

## 50 Kaissar, Bou Nassif, Bouridane 2026, Future Internet 18:234 — prior survey (Tier B context), FT
- PRISMA systematic survey of QML for network IDS, peer-reviewed studies to Jan 2026; 25 primary studies after filtering.
- Findings: most rely on simulators and legacy datasets (KDD/NSL-KDD); inconsistent metrics; many omit circuit depth/qubit counts → reproducibility gap.
- Gap vs our review: catalogues methods/metrics; does not audit baselines, split leakage, ablation, or grid-specific operating constraints.

## 51 Ullah 2026, arXiv 2609.18847 — prior review (grid QC context), FT
- Broad review of quantum computing (HHL, QAOA, VQE, QML) for grid operations: PMU placement, state estimation, unit commitment, stability, anomaly detection, fault diagnostics; hardware/simulator platforms (Sec. IV); NISQ vs fault-tolerant framing.
- Gap vs our review: security/IDS is one subsection among many; no evidence-quality appraisal of QML-IDS claims.

## Prior surveys also cited from earlier work: Vigneshwaran et al. 2026 Comput. Sci. Rev. (QML for IDS survey; read earlier in session).

## CORPUS STATUS: 39 full texts read (07 Said 2023 … 51), duplicate Saber removed; #29 not obtained; 11 paywalled excluded.
