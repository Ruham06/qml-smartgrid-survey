# Actual targeted critical narrative review: searches and selection

## Retrieval dates and limits

Original source searches took place on **2026-11-01**; source-specific author, publisher, DOI and repository checks were added on **2026-11-03**. The revised eligibility cutoff is **2026-11-03**. The file `search_log.csv` preserves the earlier baseline log and records the later DOI/document-level lookups, checked URLs and access limitations. For November 3 lookups, the original verbatim web-query strings were not retained, so `exact_query_or_document` stores known DOI/document identities rather than invented queries. Search hit counts were not recorded. These are not Scopus or Web of Science indexed-database searches.

## Selection rule and sample interpretation

The analytic sample comprises 11 targeted application publications: directly electrical smart-grid data/testbed studies (G), smart-grid-motivated generic network IDS/optimizer studies (M), plus separately interpreted methodological/contextual sources. The sample is purposive, not complete for all QML grid security literature; the 11-record denominator must not be extrapolated to the field. Seven adjacent surveys serve as comparators, not a separate primary-study population. DOI duplicates are collapsed; probable conference/journal families are flagged with `study_family_id` rather than automatically treated as independent replications or duplicate records.

## Full text and source access

Of 11 selected publications, **five** were assessed at full-text or full-HTML level (Said 2023, Said et al. 2024, Blazakis 2025, Cheng 2025, Islam 2026 arXiv v1). **Six** remain publisher/author abstract or metadata access only (Hammadia 2025, Hammadia 2026, Saber 2026, Huang 2026, Xue 2021, Charnaux 2026). Full text means inspected, not independently reproduced; inaccessible methods are U (cannot assess), not documented failures.

## Appraisal

The primary evidence is recorded in `../supplement/evidence_ledger.csv`, and each of 8 criteria for each of 11 publications has a separate `../supplement/criterion_appraisal.csv` row recording access, observation, location, judgement and bounded inference (88 rows). S/P/U/NA rules appear in `../supplement/CODING_RULES.md`. Unknown fields are not numerical zeroes and algorithm accuracies from incompatible data are not pooled.

## Versioned preprint policy

Islam's LightGBM split example is assigned to arXiv **2608.15617v1**, published 2026-08-16. A living GitHub model card was previously consulted, but the later model-card figures (e.g., +/-0.008) are excluded from new numerical claims until the repository commit is pinned. This separation avoids retrospective merging of August preprint and subsequent September repository material.

## Not performed

No exhaustive indexed-database retrieval, DOI-wide completeness test, double reviewer screening, registered PRISMA procedure, meta-analysis, author-code reruns, independent QPU experiments, OPAL-RT tests or utility field validation were carried out. No actual study quality score or safety certification is claimed.
