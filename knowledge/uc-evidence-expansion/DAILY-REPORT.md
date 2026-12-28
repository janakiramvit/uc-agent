# UC evidence discovery - daily report 2026-12-28

Run `uc-exp-558c4c16d011` - https://github.com/janakiramvit/uc-agent/actions/runs/52410343177

> Discovery and staging only. Nothing here is approved, published or promoted; every new record is `pending_clinical_review` and every claim needs full-text verification.

## Alerts

- **WARNING** `ACCESS_LIMITED` (aga): gastro.org: robots.txt disallows automated access to /guidelines/; covered via other channel only
- **WARNING** `ACCESS_LIMITED` (ecco): www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients); covered via other channel only
- **INFO** `NO_NEW_RECORDS` (acg): provider healthy (wide-window canary returned 7); no new matching records in 2026-12-26 .. 2026-12-28
- **INFO** `NO_NEW_RECORDS` (aga): provider healthy (wide-window canary returned 11); no new matching records in 2026-12-26 .. 2026-12-28
- **INFO** `NO_NEW_RECORDS` (bsg): provider healthy (wide-window canary returned 7); no new matching records in 2026-12-26 .. 2026-12-28
- **INFO** `NO_NEW_RECORDS` (ecco): provider healthy (wide-window canary returned 8); no new matching records in 2026-12-26 .. 2026-12-28
- **INFO** `NO_NEW_RECORDS` (nice): provider healthy (wide-window canary returned 2); no new matching records in 2026-12-26 .. 2026-12-28

## Provider health

| Provider | Type | Status | Window | Searches | Hits | Returned | Screened | Dupes | Rejected | Deferred | Accepted | Claims | Cutoff advanced |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ClinicalTrials.gov | ongoing_trial | **OK** | 2026-12-26 .. 2026-12-28 | 3 | 22 | 22 | 22 | 7 | 0 | 0 | 15 | 0 | yes |
| AGA guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-26 .. 2026-12-28 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ACG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-26 .. 2026-12-28 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ECCO guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-26 .. 2026-12-28 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| NICE guidance | clinical_guideline | **NO NEW RECORDS** | 2026-12-26 .. 2026-12-28 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| BSG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-26 .. 2026-12-28 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| Europe PMC | published_study | **OK** | 2026-12-20 .. 2026-12-28 | 11 | 118 | 118 | 113 | 90 | 16 | 12 | 0 | 0 | yes |
| PubMed/MEDLINE | published_study | **OK** | 2026-12-26 .. 2026-12-28 | 6 | 21 | 21 | 20 | 2 | 8 | 1 | 10 | 20 | yes |
| **All** | | | | 36 | | 161 | 155 | 99 | 24 | 13 | 25 | 20 | |

## Per-provider detail

### ClinicalTrials.gov

- Status: **OK**; evidence type: `ongoing_trial`
- Window: 2026-12-26 .. 2026-12-28
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-26,2026-12-26]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-27,2026-12-27]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-28,2026-12-28]`
- Canary (wide window, same syntax): 560
- Duplicates: 0 cross-provider/in-provider, 7 already seen in earlier runs

### AGA guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-26 .. 2026-12-28
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/26..2026/12/26]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/27..2026/12/27]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/28..2026/12/28]`
- Canary (wide window, same syntax): 11
- Zero-result reason: provider healthy (wide-window canary returned 11); no new matching records in 2026-12-26 .. 2026-12-28
- Access limitation: gastro.org: robots.txt disallows automated access to /guidelines/

### ACG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-26 .. 2026-12-28
- Query (this provider's own syntax): `site:gi.org (robots-permitting listing; window 2026-12-26..2026-12-28) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/26..2026/12/26]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/27..2026/12/27]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/28..2026/12/28]`
- Canary (wide window, same syntax): 7
- Zero-result reason: provider healthy (wide-window canary returned 7); no new matching records in 2026-12-26 .. 2026-12-28

### ECCO guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-26 .. 2026-12-28
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/26..2026/12/26]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/27..2026/12/27]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/28..2026/12/28]`
- Canary (wide window, same syntax): 8
- Zero-result reason: provider healthy (wide-window canary returned 8); no new matching records in 2026-12-26 .. 2026-12-28
- Access limitation: www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients)

### NICE guidance

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-26 .. 2026-12-28
- Query (this provider's own syntax): `site:www.nice.org.uk (robots-permitting listing; window 2026-12-26..2026-12-28)`
- Canary (wide window, same syntax): 2
- Zero-result reason: provider healthy (wide-window canary returned 2); no new matching records in 2026-12-26 .. 2026-12-28

### BSG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-26 .. 2026-12-28
- Query (this provider's own syntax): `site:www.bsg.org.uk (robots-permitting listing; window 2026-12-26..2026-12-28) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/26..2026/12/26]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/27..2026/12/27]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/28..2026/12/28]`
- Canary (wide window, same syntax): 7
- Zero-result reason: provider healthy (wide-window canary returned 7); no new matching records in 2026-12-26 .. 2026-12-28

### Europe PMC

- Status: **OK**; evidence type: `published_study`
- Window: 2026-12-20 .. 2026-12-28
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-20 TO 2026-12-20]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-21 TO 2026-12-21]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-22 TO 2026-12-22]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-23 TO 2026-12-23]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-24 TO 2026-12-24]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-25 TO 2026-12-25]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-26 TO 2026-12-26]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-27 TO 2026-12-27]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-28 TO 2026-12-28]) NOT SRC:PPR`
- Canary (wide window, same syntax): 14676
- Duplicates: 5 cross-provider/in-provider, 85 already seen in earlier runs
- Rejected: not_relevant x16
- Deferred: missing_required_metadata x12

### PubMed/MEDLINE

- Status: **OK**; evidence type: `published_study`
- Window: 2026-12-26 .. 2026-12-28
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/26..2026/12/26]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/27..2026/12/27]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/28..2026/12/28]`
- Canary (wide window, same syntax): 4546
- Duplicates: 1 cross-provider/in-provider, 1 already seen in earlier runs
- Rejected: not_relevant x8
- Deferred: no_usable_abstract x1

## Accepted this run (staging only)

- `SRC-639` [ongoing_trial] A Randomized, Double-Blind, Placebo-Controlled, Multicenter Phase I/IIa Clinical Study to Evaluate the Safety, Tolerability, Pharmacokinetics, and Preliminary Efficacy of BA2201 Injection Administered Subcutaneously in Healthy Participants and Patients With Moderately to Severely Active Ulcerative Colitis
- `SRC-640` [published_study] Development and Validation of a Foundation Model-Based System for Neoplasia Detection in Ulcerative Colitis Patients: A Multicenter Study
- `SRC-641` [ongoing_trial] STOP-UC: De-escalation of Therapy in Patients With Ulcerative Colitis With Histological Remission
- `SRC-642` [published_study] Cross-kingdom miR166 delivery via Pulsatilla chinensis-derived nanovesicles alleviates ulcerative colitis by a dual-pathway regulation of macrophage inflammation
- `SRC-643` [published_study] New-onset heart failure following tumor necrosis factor-alpha antagonist in a patient with acute severe ulcerative colitis: A case report
- `SRC-644` [ongoing_trial] Global Observational Safety Database Study of Allogeneic Umbilical Cord-Derived Allograft Procedures
- `SRC-645` [published_study] Enoxaparin thromboprophylaxis and early bleeding in hospitalized children with ulcerative colitis: A risk-set propensity score-matched cohort study
- `SRC-646` [ongoing_trial] Guselkumab: A Real Life Non-Interventional, Persistence and Effectiveness Study in Patients With Crohn's Disease or Ulcerative Colitis
- `SRC-647` [ongoing_trial] A Phase 2a, Single-Arm, Open-Label Trial to Evaluate the Safety, Tolerability, Pharmacokinetics, and Pharmacodynamic Effects of Mezagitamab (TAK-079) in Participants With Moderate-to-Severe Active Ulcerative Colitis (UC)
- `SRC-648` [completed_trial_record] Boom-IBD Clinical Trial (Feasibility IDE)
- `SRC-649` [ongoing_trial] INSIGHT-IBD Pragmatic Study: Investigation of Mirikizumab in Real World Settings for Mirikizumab
- `SRC-650` [published_study] Intestinal heterogeneity in two children with TNFRSF13B-associated pediatric enteropathy: a case report
- `SRC-651` [completed_trial_record] EFFICACI : EFFicacy of Intravenous Infliximab Versus Vedolizumab After Failure of subCutaneous Anti-TNF in Patients With UlCerative Colitis : A Double Blinded Randomized Clinical Trial
- `SRC-652` [published_study] Biological recovery during remission in ulcerative colitis: a multidomain framework for relapse susceptibility
- `SRC-653` [ongoing_trial] Efficacy of Microbiome Manipulation Strategies Fecal Microbial Transplant or Anti-inflammatory Diet or Both With Advanced Therapies BiOlOgics and Small Molecules to Break the Therapeutic Ceiling in Active Ulcerative Colitis BOOST-UC A Multicenter Double Blind Factorial Randomized Controlled Trial
- `SRC-654` [published_study] Transposing a microbiome precision medicine framework from ulcerative colitis to immunotherapy: toward biomarker-guided patient stratification
- `SRC-655` [ongoing_trial] Guselkumab Assessment in Moderate-to-Severe Inflammatory Bowel Disease (IBD) Observational Study in a Real Life Italian Setting
- `SRC-656` [completed_trial_record] Drug Retention in Vedolizumab-treated Patients With Active UC After the Addition of Adjunct CurQD: A Retrospective Cohort Study
- `SRC-657` [published_study] New and emerging targeted therapies for ulcerative colitis: evidence and clinical positioning
- `SRC-658` [ongoing_trial] A Phase III, Multicenter, Double-Blind, Placebo-Controlled, Treat-Through Study to Assess the Efficacy and Safety of Induction and Maintenance Therapy With RO7790121 in Patients With Moderately to Severely Active Ulcerative Colitis
- `SRC-659` [published_study] Real-world efficacy and safety of etrasimod in ulcerative colitis: data from the population-based registry CREdIT
- `SRC-660` [ongoing_trial] Group-based Virtual Psychotherapy Intervention for Anxiety and Depression in Patients With Inflammatory Bowel Disease
- `SRC-661` [published_study] How to Choose Among Interleukin-23 Inhibitors for Inflammatory Bowel Disease
- `SRC-662` [ongoing_trial] A Multicenter Study to Evaluate the Efficacy, Safety, Tolerability, and Pharmacokinetics of Filgotinib, With Single Arm Induction and Maintenance, in Pediatric Subjects (8 to <18 Years of Age) With Moderately to Severely Active Ulcerative Colitis
- `SRC-663` [ongoing_trial] Efficacy of Microbiome Manipulation Strategies (fecAL Microbial Transplantation OR Anti-inflammatory diEt OR Both) in Combination With 5-aminosalicylic Acid for Induction and Maintenance of Remission in Patients With Mild to Moderate tReatment Naive Active Ulcerative Colitis: a Multicentre Double-blind Factorial Randomized Controlled Trial(ALTER-UC)
