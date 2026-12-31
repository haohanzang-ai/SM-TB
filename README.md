# SM-TB: Can smoking interfere with early RNA warning of tuberculosis progression?

**A computational biology project investigating whether smoking changes the reliability of early blood RNA warnings of tuberculosis (TB) progression.** The preliminary healthy-donor experiment is complete; the prospective prediction question remains untested.

## Main research direction — December 31, 2026

**The goal is to predict progression before active TB, not merely measure smoking-related RNA changes.** After evidence of TB infection, many people remain well; others develop disease. RNA signatures measure the host immune response and could help identify people at increased risk. Smoking may affect both the underlying risk and the warning signal. These are different questions.

### Proposed hypothesis and purpose

Among asymptomatic people with evidence of TB infection, does a history of smoking change how reliably a published RNA test identifies people who will develop TB? If so, can a revised interpretation retain the early disease signal without introducing excessive false positives? A shorter warning window is a separate hypothesis, requiring repeated samples before diagnosis. A positive TB infection test is not proof that viable latent bacteria are present.

### Experimental design and findings so far

- **Clinical failure mode:** compare the fraction of future cases missed at a published test threshold between people with and without a smoking history, with a fixed follow-up period. Also measure how well a negative result reduces already-existing risk, and how many nonprogressors are incorrectly flagged. Higher underlying risk alone can increase the number of missed people without degrading the test.
- **Mechanistic stress test:** estimate a smoking-associated RNA expression pattern in independent published datasets, then test whether a model is sensitive to hypothetical shifts along that pattern in real, prediagnosis TB datasets. This is a computational robustness experiment, not observed clinical validation of smoking-specific failure. A proposed correction must retain real disease prediction.
- **Independent validation:** use new donors/cohorts from those used to develop the correction; never optimize and validate a correction on the same small dataset.
- **Current finding:** [Mulenga 2022](https://doi.org/10.1016/j.ebiom.2022.103886) already examined smoking as a factor influencing RISK11 and its predictive performance. [Mulenga 2026](https://doi.org/10.1093/infdis/jiag100) found an association between smoking history and later TB in the same CORTIS cohort; neither establishes a clinically actionable failure mode. [CORTIS](https://doi.org/10.1016/S1473-3099(20)30914-2) had only 24 strict incident cases in untreated observation arms before our target exclusions. Our exact statistical design screen shows that even an optimistic 12-versus-12 case split would have only about 9% power to identify an illustrative 20-percentage-point sensitivity reduction. These calculations are not patient results.
- **Biological anchor:** [Branchett et al. 2026](https://doi.org/10.1038/s41590-026-02544-0) reported airway immune programs associated with subsequent TB progression, and described smoking-associated expression. Only 11 contacts progressed; this is not adequate for definitive smoking-specific prediction. The preliminary GBP5 experiment below is supporting context, not a clinical prediction finding.

### Limits and next decision

No adequately sized publicly accessible cohort with verified linked smoking history, RNA, and incident TB has been found. CORTIS file access and donor linkage are not yet verified from individual records; its published counts already rule out definitive subgroup inference at the proposed resolution. The direct prognostic experiment therefore remains **NO-GO for a definitive claim**, and is eligible only for a blinded data-eligibility audit when the source files are obtained. The robustness experiment remains in development; no actual smoking perturbation or revised score has been applied to patient expression data. We will not substitute active TB diagnosis for progression or claim a corrected test without independent evidence.

See `progression/PROGRESSION_PIVOT_2026-12-31.md` inside the v4 archive for the evidence audit, endpoint specification, data links, exact design screen, mathematical counterexamples, and next-stage plan.

### Prediagnosis tipping-point experiment (v9, December 31, 2026)

**Gate 1 FAIL; Gate 2 not run.** The local GC6-74 (GSE94438) metadata contain 434 sample records, 334 nonmissing participant IDs, and diagnosis timing in whole months rather than verified exact days. Six baseline-control duplicate groups also need specimen-level resolution. ACS (GSE79362) has 355 samples but no verified subject, visit, or exact diagnosis-day link. Both local records contain zero expression rows; no log-scale or complete-panel quality is verified. No additional smoking analysis, patient RNA scores, thresholds, sensitivity, tipping-point estimates or bootstraps were run. A future cohort-native threshold fragility test would evaluate hypothetical score suppression, not directly attribute effects to smoking. Obtain documented sample linkage, diagnosis dates and expression matrices before rerunning the gate. See `progression/PREDIAGNOSIS_V09_GATE1_RESULTS.md`, `prediagnosis_gate_v09.py` and `prediagnosis_gate_v09.json` in v9.

### Multi-signature architecture and stress-test development (v8, December 31, 2026)

We expanded the smoking exposure experiment to the published Sweeney3, Gupta-style Suliman4 and RISK6geo scores where all component genes could be measured. Another 48,000 joint bootstrap fits were valid. Suliman4 shows a negative exploratory association in PREDICT (−0.652 SD, 95% CI −1.147 to −0.107); Sweeney3 remains negatively associated in BioServe. Every within-cohort pairwise absolute score-effect difference interval crossed zero. RISK6geo failed its complete-panel gate in three cohorts; we did not substitute genes. Sweeney3's partial cancellation in QASMC was not reproduced elsewhere; neither architecture superiority nor clinical robustness is established.

We implemented the exact hypothetical suppression distance needed to cause a chosen absolute loss of fixed-threshold sensitivity. This passed 1,965 random synthetic boundary checks and fixed tie/zero/attainability tests, but does **not** identify a smoking-associated clinical shift. No prediagnosis RNA or patient outcome data were inspected. NOWAC's binary smoking question relates to exposure over the preceding week and is not verified lifetime never-smoking; no measured white-cell counts found in public metadata. Next: establish independent exposure and target-native threshold/landmark eligibility, then review clinical stress-test protocol. Full record: `progression/ARCHITECTURE_V08_RESULTS.md`.

### Larger-cohort replication (v7, December 31, 2026)

The full E-MTAB-5278 QASMC matrix was recovered (70,511,889 bytes, 224 linked arrays). We analyzed 58 current and 57 never-smokers without COPD after consolidating one duplicate source. The score change was −0.050 native-scale units (95% HC3 CI −0.271 to +0.171), far smaller in point estimate than BioServe. Both expected smoking control genes were recovered. The signature's gene weights partially canceled the observed GBP5 shift; this is a mathematical observation, not proof of cellular mechanism or clinical protection.

| Cohort | Smoking shift in cohort-specific composite SD units (95% bootstrap CI) |
|---|---|
| Estonia | +0.417 (−0.308, +1.290) |
| PREDICT | −0.512 (−1.344, +0.305) |
| BioServe | −0.737 (−1.355, −0.286) |
| QASMC | −0.069 (−0.346, +0.232) |

All 48,000 joint bootstrap fits were valid. We recomputed both score effect and never-smoker composite SD on each draw, preserving the original gene weights. Scaling by composite SD does not establish transport across assays or populations; exact synthetic counterexamples show why. No pooled effect or clinical prediction claim is justified. QASMC and BioServe are distinct collections in the same tobacco-industry-sponsored program, not independently sponsored replications. No new TB patient RNA or outcomes were analyzed.

**Next:** independently verify the effect and conditional versus total associations with measured cell counts. Continue searching for a credible same-assay calibration bridge and eligible incident-TB cohorts. See `progression/EXPOSURE_V07_RESULTS.md` in v7 for complete methods, source audit, estimates and decision criteria.

### Executed smoking exposure experiment (v6, December 31, 2026)

We estimated the complete Sweeney3 score (average of GBP5 and DUSP3 minus KLF2, on each assay’s own log-scale) in three publicly archived adult whole-blood datasets. This is **new human-data evidence**, not a TB patient experiment or a simulation.

| Dataset | Smoking contrast | Estimated score change (95% CI) |
|---|---|---|
| [GSE68549](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE68549) | 16 current / 24 never | +0.178 (−0.195, +0.551) |
| [GSE20681](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE20681) | 46 eligible matched CAD pairs; 16 smoking-discordant | −0.024 (−0.066, +0.019) |
| [E-MTAB-5279](https://www.ebi.ac.uk/biostudies/ArrayExpress/studies/E-MTAB-5279) | 27 current / 28 never | −0.438 (−0.732, −0.144) |

The third cohort shows an exploratory decrease driven mainly by GBP5, which could hypothetically mask a rising TB risk score. The first two estimates are inconclusive; no reproducible transferable smoking shift is established. The third study was industry-sponsored and its exact custom CDF version could not be independently verified. Age/sex were adjusted or matched; measured leukocyte counts are absent. Native platform units differ. The actual effect on early TB prediction remains unknown.

All three recovered at least one expected smoking-positive control, 4,000 bootstrap fits each were valid, and the direct score regression agreed with the gene-weighted estimate and covariance calculation to numerical precision. A separate five-test synthetic downstream uncertainty routine passed. No TB RNA or outcomes were inspected for these experiments. An additional larger cohort E-MTAB-5278 was held because its matrix download was incomplete; significant-only lists from larger published studies cannot supply missing gene coefficients.

**Next gate:** complete E-MTAB-5278 and seek genuinely independent, assay-compatible adult cohorts with smoking and measured cell counts. Replicate the signed effect before transferring it into prediagnosis TB samples; preserve inconclusive and opposite-direction estimates. Do not claim false negatives, lead-time loss, or a corrected diagnostic test without clinical evidence. Full code, plans, aggregate results and input hashes: `progression/EXPOSURE_AUDIT_V06_RESULTS.md` in v6.

### Lead-time feasibility update (v5 design proposal)

A new metadata-only audit confirmed that GC6 includes ages 8–60 (six missing age records). It contains 334 nonmissing subject IDs (v9 corrected the earlier count that included NA), of which 72 have at least two valid scheduled visit labels; 35 have baseline and month 6, 15 have months 6 and 18, and 34 have baseline and month 18 (overlapping counts, before patient eligibility). The earlier v4 gate treated six missing visit labels as valid values; the total with multiple valid visits remains 72, but duplicate valid subject/visit records are 16 rather than 21. ACS has 355 records aged 12–18, with no explicit subject/visit linkage in the inspected metadata. Neither public metadata release contains smoking fields. These findings rule out a direct smoking-specific three-month lead-time estimate from the inspected records.

The proposed primary computational experiment therefore remains fixed-threshold, paired sensitivity and specificity change under an independently estimated smoking-associated RNA shift in genuine prediagnosis samples. A six-month landmark horizon is proposed, not locked; exact timing of the earliest alert is exploratory and constrained by the sampling schedule. An illustrative 10-percentage-point harm margin is not a WHO clinical recommendation. No new clinical scores or outcomes were analyzed. See `progression/LEAD_TIME_SAP_V05_PROPOSAL.md`, `leadtime_gate_v05.py` and `leadtime_gate_v05.json` in the v5 archive.

### New evidence and experimental development (v4)

The research now focuses on whether independently measured smoking-linked RNA patterns can imitate or mask the early TB signal, and whether correcting that distortion would preserve real progression prediction. The full evidence audit corrected several overgeneralizations: some TB panels originated in diagnostic studies, smoking can enhance or suppress different immune responses, and prior RISK11 studies already investigated smoking-associated score shifts. No smoking-specific loss of clinical predictive accuracy is established.

An outcome-blind assay audit confirmed that the existing healthy-donor experiment contains just one of the three Sweeney3 genes (GBP5), not enough to calculate the whole signature. GC6 has 72 subjects with multiple distinct visit labels but no recorded public smoking field; the usable prediagnosis sample pairs are not yet established. We identified additional exposure-only candidate cohorts with current/never status (GSE68549, GSE20681), but these cannot measure actual TB progression. Their published group sizes imply limited precision.

A new mathematical design experiment compared a single RNA score with a change between two visits. In hypothetical scenarios, a stable smoking-associated offset cancels when using the change score. But if the TB signal was already elevated at the first visit, the change loses predictive information; if the exposure effect itself changes, the interference returns. These are simulations, not clinical findings. The complete source and decision register is in `progression/SM_TB_EVIDENCE_AND_PROTOCOL_V04_DRAFT.md`; real-data execution remains pending a separate reviewed protocol.

---

## Completed preliminary study: GBP5

### Purpose

Some experimental blood tests for TB look at how active certain human genes are. They measure RNA, a molecule cells make when they use a gene. One [published three-gene test](https://doi.org/10.1016/S2213-2600(16)00048-5) includes a gene called **GBP5**. We wanted to understand whether smoking history might help explain why its RNA levels vary across people.

### Hypothesis

We predicted that the difference in GBP5 activity between two bacterial stimuli would depend on smoking status. The study plan allowed for a difference in either direction.

### Experimental design

We reanalyzed [published Milieu Intérieur data](https://doi.org/10.1073/pnas.1714765115) from **159 current smokers and 424 people who had never smoked**.

1. The original researchers divided each donor’s blood into samples. One was exposed to BCG, a weakened bacterium used in the TB vaccine. Another was exposed to *Staphylococcus aureus*, a different bacterium. A third received neither stimulus.
2. We compared GBP5 RNA after 22 hours in the two stimulated samples from each person. This lets each donor serve as their own comparison.
3. We compared that within-person difference across smoking groups, accounting for age, body mass index, sex, a marker of past viral infection (CMV), and laboratory batch.
4. For 491 donors with complete blood counts, we also accounted for seven types of immune cells measured before stimulation.

We specified the main comparison before examining the results. The laboratory exposures took place in blood samples. People chose their own smoking behavior.

### Findings

The **ratio of GBP5 RNA in the BCG sample to RNA in the *S. aureus* sample was about 29% higher** in current smokers after adjustment. The 95% confidence interval ranged from about 18% to 41% higher. This percentage describes the balance between the two samples. It says nothing directly about a person’s chance of developing TB.

**Why the comparison matters.** In unstimulated samples, current smokers had lower GBP5 RNA on average after adjustment. A bigger rise from that lower starting point does not necessarily mean a higher final level. The main comparison avoids that ambiguity by comparing the two stimulated samples directly. If we subtract the same starting value from both readings on the log scale, it cancels out.

| Check | What we learned |
|---|---|
| Compare each stimulus with the unstimulated sample | The increase after BCG was larger in current smokers. For *S. aureus*, the data were compatible with either a small decrease or an increase in the group difference. |
| Compare the same 491 donors before and after adjusting for cell counts | The estimated difference shifted from 0.424 to 0.394 log₂ units. Measured cell counts alone did not explain the result in this model. |
| Recalculate with separate statistical code | All seven model summaries agreed to numerical precision. Both implementations used the same donors and shared a low-level file reader. |

The main estimate was **+0.365 log₂ units** (95% confidence interval 0.234 to 0.497, p = 7.19 × 10⁻⁸). The 29% figure comes from converting that estimate back to a ratio.

### Limitations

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

1. Audit the original CORTIS [ADSL](https://doi.org/10.25375/uct.13573337.v1), [head-to-head score files](https://doi.org/10.25375/uct.14999895.v1), and [serial measurements](https://doi.org/10.25375/uct.14610582.v1) for linkage, follow-up and event eligibility, using no RNA values. Do not interpret an underpowered negative result as absence of failure.
2. Verify independent exposure-only datasets with interpretable gene expression effect sizes, then develop a locked stress-test protocol using actual prediagnosis progression cohorts. 
3. Review independently measured airway cell states while retaining the distinction between mechanistic plausibility and blood test prediction.
4. Continue seeking an independent clinical cohort with adequate subgroup event counts. Keep the preliminary MI replication and its limitations archived.

## Research records

**Latest research checkpoint (v9):** [SM-TB_Research_Checkpoint_2026-12-31_v9.zip](SM-TB_Research_Checkpoint_2026-12-31_v9.zip). Strict two-cohort eligibility audit; failed Gate 1, no patient scores or tipping-point estimates.

**Previous research checkpoint (v8):** [SM-TB_Research_Checkpoint_2026-12-31_v8.zip](https://github.com/haohanzang-ai/SM-TB/blob/main/SM-TB_Research_Checkpoint_2026-12-31_v8.zip). Multi-signature exposure benchmarking, NOWAC source audit and exact synthetic tipping-point verification.

**Previous research checkpoint (v7):** [SM-TB_Research_Checkpoint_2026-12-31_v7.zip](https://github.com/haohanzang-ai/SM-TB/blob/main/SM-TB_Research_Checkpoint_2026-12-31_v7.zip). Complete QASMC replication, composite standardization across four cohorts, 48,000 bootstrap fits and calibration counterexamples.

**Previous research checkpoint (v6):** [SM-TB_Research_Checkpoint_2026-12-31_v6.zip](https://github.com/haohanzang-ai/SM-TB/blob/main/SM-TB_Research_Checkpoint_2026-12-31_v6.zip). New exposure-only analyses with three cohorts, full aggregate covariances, bootstrap results and explicit transport HOLD.

**Previous research checkpoint (v5):** [SM-TB_Research_Checkpoint_2026-12-31_v5.zip](https://github.com/haohanzang-ai/SM-TB/blob/main/SM-TB_Research_Checkpoint_2026-12-31_v5.zip). Includes the v5 lead-time feasibility proposal, corrected visit audit, reproducible design checks and all earlier artifacts; no new clinical analysis.

**Previous research checkpoint (v4):** [SM-TB_Research_Checkpoint_2026-12-31_v4.zip](https://github.com/haohanzang-ai/SM-TB/blob/main/SM-TB_Research_Checkpoint_2026-12-31_v4.zip). This archive preserves the prior checkpoint and includes the v4 source audit, assay and visit eligibility checks, exposure-cohort precision and serial-offset design simulations. The archive has a SHA-256 manifest. Paths below refer to files within this checkpoint. Only aggregate research results and code are included; no individual patient data are redistributed.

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
| Progression-focused clinical redesign (`progression/PROGRESSION_PIVOT_2026-12-31.md`) | DRAFT; definitive analysis NO-GO | Public counts insufficient; exact design calculations executed, no patient outcome analysis. |
| Prognostic robustness development (`progression/stress_test_geometry.py`) | Design-only check complete | Removing a smoking-aligned expression program may erase disease signal. No real-data correction or subgroup failure demonstrated. |
| Smoking-specific design update (`progression/SM_TB_EVIDENCE_AND_PROTOCOL_V04_DRAFT.md`) | DRAFT; design checks executed | Complete panel missing from MI; GC6 visit coverage, exposure precision, and serial-offset limitations checked; no new patient estimates. |
| Sweeney3 smoking exposure audit (v6) | Exploratory executed; clinical transport HOLD | Three cohorts, one negative association; no replicated transferable effect. |
| QASMC replication and composite standardization (v7) | Executed; transport HOLD | New QASMC estimate near zero; no reproducible transferable suppression. |
| Multi-signature architecture v8 | Exploratory executed; patient-stage HOLD | No confirmed comparative resistance; synthetic tipping point verified. |
