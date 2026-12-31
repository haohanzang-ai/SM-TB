# Does smoking change how we interpret a blood marker linked to tuberculosis?

**In 583 healthy donors, the balance of a gene’s activity under two laboratory conditions differed between current smokers and people who had never smoked.** Whether that difference affects tuberculosis (TB) testing in patients remains unknown.

## Purpose

Some experimental blood tests for TB look at how active certain human genes are. They measure RNA, a molecule cells make when they use a gene. One [published three-gene test](https://doi.org/10.1016/S2213-2600(16)00048-5) includes a gene called **GBP5**. We wanted to understand whether smoking history might help explain why its RNA levels vary across people.

## Hypothesis

We predicted that the difference in GBP5 activity between two bacterial stimuli would depend on smoking status. The study plan allowed for a difference in either direction.

## Experimental design

We reanalyzed [published Milieu Intérieur data](https://doi.org/10.1073/pnas.1714765115) from **159 current smokers and 424 people who had never smoked**.

1. The original researchers divided each donor’s blood into samples. One was exposed to BCG, a weakened bacterium used in the TB vaccine. Another was exposed to *Staphylococcus aureus*, a different bacterium. A third received neither stimulus.
2. We compared GBP5 RNA after 22 hours in the two stimulated samples from each person. This lets each donor serve as their own comparison.
3. We compared that within-person difference across smoking groups, accounting for age, body mass index, sex, a marker of past viral infection (CMV), and laboratory batch.
4. For 491 donors with complete blood counts, we also accounted for seven types of immune cells measured before stimulation.

We specified the main comparison before examining the results. The laboratory exposures took place in blood samples. People chose their own smoking behavior.

## Findings

The **ratio of GBP5 RNA in the BCG sample to RNA in the *S. aureus* sample was about 29% higher** in current smokers after adjustment. The 95% confidence interval ranged from about 18% to 41% higher. This percentage describes the balance between the two samples. It says nothing directly about a person’s chance of developing TB.

**Why the comparison matters.** In unstimulated samples, current smokers had lower GBP5 RNA on average after adjustment. A bigger rise from that lower starting point does not necessarily mean a higher final level. The main comparison avoids that ambiguity by comparing the two stimulated samples directly. If we subtract the same starting value from both readings on the log scale, it cancels out.

| Check | What we learned |
|---|---|
| Compare each stimulus with the unstimulated sample | The increase after BCG was larger in current smokers. For *S. aureus*, the data were compatible with either a small decrease or an increase in the group difference. |
| Compare the same 491 donors before and after adjusting for cell counts | The estimated difference shifted from 0.424 to 0.394 log₂ units. Measured cell counts alone did not explain the result in this model. |
| Recalculate with separate statistical code | All seven model summaries agreed to numerical precision. Both implementations used the same donors and shared a low-level file reader. |

The main estimate was **+0.365 log₂ units** (95% confidence interval 0.234 to 0.497, p = 7.19 × 10⁻⁸). The 29% figure comes from converting that estimate back to a ratio.

## Limitations

- Smoking was observational. Other differences between groups could contribute to the association.
- Whole blood mixes many cells. We cannot tell which cells changed their activity. Missing counts excluded 92 donors from the cell-count analysis.
- BCG and *S. aureus* differ in many ways. This comparison cannot establish a response unique to TB, stronger immunity, or protection from disease.
- We studied one gene in healthy volunteers from one cohort. We have no evidence here that smoking changes the accuracy of a complete TB test.
- [Prior work in the same volunteers](https://doi.org/10.1038/s41586-023-06968-8) already linked smoking to immune signaling. It provides biological context but cannot independently confirm this finding.

## Follow-up investigation (December 31, 2026)

We audited the released [Muwanga clinical dataset](https://doi.org/10.25375/uct.25650933.v1), which contains 541 patients and almost complete test scores. Its public metadata do not contain individual smoking histories. We therefore cannot compare TB test performance between smokers and never-smokers in that release. This is a data eligibility finding, not a clinical result.

We also ran 75,000 **simulated** clinical studies to assess the precision of candidate datasets. Under an illustrative scenario of a 0.10 decrease in diagnostic AUC (a measure of how well the test separates TB from other illnesses), the estimated detection probability was 37% for the published Muwanga group sizes and 10% for a smaller US cohort. These are simulations, not patient findings. Even if smoking labels became available, a moderate difference could be missed.

A separate mathematical demonstration showed that changes in the activity of individual cells or changes in unmeasured immune-cell subtypes could both produce the observed GBP5 contrasts. This means the original results cannot determine the mechanism. Published work independently supports the biological plausibility of both explanations: [Corleis et al. (2023)](https://doi.org/10.1126/scitranslmed.adg3451), [Wang et al. (2026)](https://doi.org/10.1002/advs.202522788) and [Llibre et al. (2022)](https://doi.org/10.3389/fimmu.2022.897193). Prior studies already describe smoking-related GBP5 changes and stimulation-dependent TB signatures; the specific paired comparison is the narrower research question.

## Next steps

1. **Clinical relevance.** Find a public cohort with participant-linked smoking status, TB diagnosis, and RNA scores, plus adequate subgroup sizes. No eligible Muwanga smoking-linked release has been verified.
2. **Independent replication.** Search for linked smoking history and paired BCG and *S. aureus* RNA measurements in another cohort. No independent dataset has yet passed these checks.
3. **Identify the cells involved.** Prioritize data measuring both immune-cell subtypes and their gene activity before and after challenge. This could distinguish changes in cell abundance from changes within individual cells.
4. **Preserve computational verification.** The alternate implementation passed; it is verification of the same data, not a replication in new people.

## Research records

**Updated research checkpoint:** [SM-TB_Research_Checkpoint_2026-12-31_v2.zip](SM-TB_Research_Checkpoint_2026-12-31_v2.zip). This contains the complete earlier checkpoint plus the new clinical eligibility audit, simulation code and results, independent cohort screen, mechanistic evidence update and synthetic counterexample. The archive has a SHA-256 manifest. Paths below refer to files within the archive. Only aggregate research results and code are included; no individual patient data are redistributed.

## Research status

| Study | Status | Key result |
|---|---|---|
| Aim 1 (`studies/aim1/`) | Historical locked results, recovered aggregates | Blood leukocyte composition was associated with published TB signature scores; internal split replication, not independent populations. |
| E-MIX (`studies/e_mix/RESULTS.md`) | Positive control failed; uninformative | Fixed-profile mixtures cannot adjudicate the mechanism here. |
| E-INT (`studies/e_int/RESULTS.md`) | Completed, mostly negative | No detected primary smoking-by-composition interaction; three signatures equivalent at the prespecified statistical resolution, two inconclusive. |
| MI-GBP5 (`studies/mi_smoking/RESULTS.md`) | Executed, locked | Current vs never smoking associated with BCG-vs-S. aureus paired GBP5 response: +0.365 log2 (95% CI 0.234–0.497), p=7.19e-8; 583 healthy donors. |
| Independent computational verification (`verification/README.md`) | PASS | Same-data alternate implementation: seven models, maximum absolute difference 3.39e-15. |
| External replication (`replication/SCREENING_UPDATE_2026-12-31.md`) | HOLD | Updated screening; no exact eligible independent cohort established. |
| Mechanistic evidence (`mechanism/EVIDENCE_UPDATE_2026-12-31.md`) | Evidence synthesis and synthetic demonstration | Distinct possible mechanisms can yield identical aggregate contrasts; no direct mechanism established. |
| Clinical translation (`clinical/ELIGIBILITY_2026-12-31.md`) | Public release NO-GO; eligibility complete | 541 matched records, no linked smoking history; simulation illustrates limited subgroup precision. No clinical outcome analysis. |


