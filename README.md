# Smoking, immune response and tuberculosis-associated RNA biomarkers (SM-TB)

Computational research into how smoking and immune-cell composition influence the biological context of blood RNA biomarkers associated with tuberculosis (TB). This is a research-in-progress repository, not a diagnostic tool or a clinically validated report.

**Checkpoint: 2026-12-31.** The Milieu Intérieur (MI) primary experiment is frozen and executed; an alternate implementation reproduced all seven aggregate models. No independent cohort or clinical validation has yet been executed.

**Complete research checkpoint:** [SM-TB_Research_Checkpoint_2026-12-31.zip](SM-TB_Research_Checkpoint_2026-12-31.zip). The archive contains the directories and files named below, with a SHA-256 manifest. The paths in the table are internal archive paths until expanded into the repository.

## Research status

| Study | Status | Key result |
|---|---|---|
| Aim 1 (`studies/aim1/`) | Historical locked results, recovered aggregates | Blood leukocyte composition was associated with published TB signature scores; internal split replication, not independent populations. |
| E-MIX (`studies/e_mix/RESULTS.md`) | Positive control failed; uninformative | Fixed-profile mixtures cannot adjudicate the mechanism here. |
| E-INT (`studies/e_int/RESULTS.md`) | Completed, mostly negative | No detected primary smoking-by-composition interaction; three signatures equivalent at the prespecified statistical resolution, two inconclusive. |
| MI-GBP5 (`studies/mi_smoking/RESULTS.md`) | Executed, locked | Current vs never smoking associated with BCG-vs-S. aureus paired GBP5 response: +0.365 log2 (95% CI 0.234–0.497), p=7.19e-8; 583 healthy donors. |
| Independent computational verification (`verification/README.md`) | PASS | Same-data alternate implementation: seven models, maximum absolute difference 3.39e-15. |
| External replication (`replication/ELIGIBILITY.md`) | HOLD | No exact eligible independent cohort established. |
| Mechanistic evidence (`mechanism/EVIDENCE.md`) | Evidence synthesis, hypotheses only | Distinct possible cellular and inflammatory mechanisms; no direct mechanism established. |
| Clinical translation (`clinical/PROTOCOL_DRAFT.md`) | Draft / eligibility | Public candidate cohorts identified; no clinical data analyzed. |

## Interpretation
GBP5 is one component of a TB-associated three-gene signature. The MI experiment tests differential RNA response to two stimuli in healthy human whole blood, not pathogenic TB infection, actual disease or diagnostic accuracy. Smoking is observational. Measured baseline cell-count adjustment does not establish a cellular mechanism. No priority or clinical utility claim.

## Reproducibility / source data
See data provenance (`studies/mi_smoking/DATA.md`), locked protocol (`studies/mi_smoking/prelock_v03/protocol_v1.md`), frozen lock (`studies/mi_smoking/prelock_v03/owner_lock_v1.json`), separate verification (`verification/README.md`), adversarial review (`reviews/2026-12-31_initial_scrutiny.md`) and current checkpoint (`reviews/2026-12-31_verification_and_translation.md`). Inputs are referenced and hashed rather than redistributed. No individual-level measurements, roster IDs or participant records in this public repository. Historic recovered artifacts are not presented as newly rerun. No licence is asserted for third-party inputs. Research code is not a medical device. Do not modify frozen files; record any successor protocols separately.
