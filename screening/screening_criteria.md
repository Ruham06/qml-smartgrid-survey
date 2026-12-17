## The task

Screen each bibliographic record (title, abstract, keywords) for a critical review of quantum machine learning (QML) for cyber-attack detection in smart grids / power systems.

INCLUDE (dec=include, why=eligible): a primary study whose method USES quantum or quantum-inspired machine learning (quantum kernels/QSVM, variational quantum circuits/VQC/QNN/QCNN, quantum autoencoders, hybrid quantum-classical models, quantum annealing for learning, or quantum-inspired learning/optimisation of a detector) AND applies it to detecting or classifying attacks, intrusions, anomalies, false data injection, electricity/energy theft, DDoS, tampering or false trips in a power system, smart grid, microgrid, substation, AMI/smart meters, PMUs, DER or energy system communications.

EXCLUDE with one reason:
- crypto_comm: quantum is used only for communication or data security (QKD, post-quantum cryptography, quantum-secure/quantum-secured channels, authentication, blockchain with PQC), even if a classical detector is also present.
- classical_only: detection uses classical ML/AI only; "quantum" appears only as future threat, outlook or a passing mention.
- no_detection: QML is used, but for forecasting, optimisation, control, scheduling, state estimation or stability without an attack/anomaly/theft detection task.
- not_power: QML detection, but not in a power/energy system (e.g. generic networks, IoT, vehicles, finance).
- review: survey, review, overview, book chapter or position paper (no new empirical method), whatever its topic.
- proceedings: conference or proceedings front matter (TYPE "Conference review", or a title that is a conference name / list of workshops).
- off_topic: anything else (quantum physics/materials, unrelated engineering).

dec=maybe when the abstract is too vague to tell whether QML is used for detection in a power system (e.g. "quantum-enhanced" framework with no detail), or when it is security-relevant stability/dynamic-security assessment using QML. Put the best-fitting reason in why (eligible if maybe-include).
note: at most 12 words naming the task and quantum method (e.g. "FDIA detection, VQC, IEEE 14-bus").

## The fields

- "dec": one of "include", "maybe", "exclude"
- "why": one of "eligible", "crypto_comm", "classical_only", "no_detection", "not_power", "review", "proceedings", "off_topic"
- "note": text
- "quote": four to ten words in a row, copied from the item, on which the answer rests; null where it rests on something that the item leaves out
