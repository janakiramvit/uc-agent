# UC evidence discovery - daily report 2026-12-04

Run `uc-exp-501e971cc436` - https://github.com/janakiramvit/uc-agent/actions/runs/47432637259

> Discovery and staging only. Nothing here is approved, published or promoted; every new record is `pending_clinical_review` and every claim needs full-text verification.

## Alerts

- **ERROR** `PROVIDER_FAILURE` (europepmc): europepmc: ReadTimeout
- **WARNING** `ACCESS_LIMITED` (aga): gastro.org: robots.txt disallows automated access to /guidelines/; covered via other channel only
- **WARNING** `ACCESS_LIMITED` (ecco): www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients); covered via other channel only
- **INFO** `NO_NEW_RECORDS` (acg): provider healthy (wide-window canary returned 7); no new matching records in 2026-12-02 .. 2026-12-04
- **INFO** `NO_NEW_RECORDS` (aga): provider healthy (wide-window canary returned 11); no new matching records in 2026-12-02 .. 2026-12-04
- **INFO** `NO_NEW_RECORDS` (bsg): provider healthy (wide-window canary returned 6); no new matching records in 2026-12-02 .. 2026-12-04
- **INFO** `NO_NEW_RECORDS` (ecco): provider healthy (wide-window canary returned 8); no new matching records in 2026-12-02 .. 2026-12-04
- **INFO** `NO_NEW_RECORDS` (nice): provider healthy (wide-window canary returned 2); no new matching records in 2026-12-02 .. 2026-12-04

## Provider health

| Provider | Type | Status | Window | Searches | Hits | Returned | Screened | Dupes | Rejected | Deferred | Accepted | Claims | Cutoff advanced |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ClinicalTrials.gov | ongoing_trial | **OK** | 2026-12-02 .. 2026-12-04 | 3 | 21 | 21 | 21 | 13 | 0 | 0 | 8 | 0 | yes |
| AGA guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-02 .. 2026-12-04 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ACG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-02 .. 2026-12-04 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ECCO guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-02 .. 2026-12-04 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| NICE guidance | clinical_guideline | **NO NEW RECORDS** | 2026-12-02 .. 2026-12-04 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| BSG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-02 .. 2026-12-04 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| Europe PMC | published_study | **FAILED** | 2026-11-26 .. 2026-12-04 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no |
| PubMed/MEDLINE | published_study | **OK** | 2026-12-02 .. 2026-12-04 | 8 | 56 | 56 | 56 | 20 | 19 | 3 | 14 | 23 | yes |
| **All** | | | | 28 | | 77 | 77 | 33 | 19 | 3 | 22 | 23 | |

## Per-provider detail

### ClinicalTrials.gov

- Status: **OK**; evidence type: `ongoing_trial`
- Window: 2026-12-02 .. 2026-12-04
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-02,2026-12-02]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-03,2026-12-03]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-04,2026-12-04]`
- Canary (wide window, same syntax): 552
- Duplicates: 0 cross-provider/in-provider, 13 already seen in earlier runs

### AGA guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-02 .. 2026-12-04
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/02..2026/12/02]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/03..2026/12/03]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/04..2026/12/04]`
- Canary (wide window, same syntax): 11
- Zero-result reason: provider healthy (wide-window canary returned 11); no new matching records in 2026-12-02 .. 2026-12-04
- Access limitation: gastro.org: robots.txt disallows automated access to /guidelines/

### ACG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-02 .. 2026-12-04
- Query (this provider's own syntax): `site:gi.org (robots-permitting listing; window 2026-12-02..2026-12-04) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/02..2026/12/02]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/03..2026/12/03]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/04..2026/12/04]`
- Canary (wide window, same syntax): 7
- Zero-result reason: provider healthy (wide-window canary returned 7); no new matching records in 2026-12-02 .. 2026-12-04

### ECCO guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-02 .. 2026-12-04
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/02..2026/12/02]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/03..2026/12/03]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/04..2026/12/04]`
- Canary (wide window, same syntax): 8
- Zero-result reason: provider healthy (wide-window canary returned 8); no new matching records in 2026-12-02 .. 2026-12-04
- Access limitation: www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients)

### NICE guidance

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-02 .. 2026-12-04
- Query (this provider's own syntax): `site:www.nice.org.uk (robots-permitting listing; window 2026-12-02..2026-12-04)`
- Canary (wide window, same syntax): 2
- Zero-result reason: provider healthy (wide-window canary returned 2); no new matching records in 2026-12-02 .. 2026-12-04

### BSG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-02 .. 2026-12-04
- Query (this provider's own syntax): `site:www.bsg.org.uk (robots-permitting listing; window 2026-12-02..2026-12-04) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/02..2026/12/02]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/03..2026/12/03]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/04..2026/12/04]`
- Canary (wide window, same syntax): 6
- Zero-result reason: provider healthy (wide-window canary returned 6); no new matching records in 2026-12-02 .. 2026-12-04

### Europe PMC

- Status: **FAILED**; evidence type: `published_study`
- Window: 2026-11-26 .. 2026-12-04
- Error: europepmc: ReadTimeout

### PubMed/MEDLINE

- Status: **OK**; evidence type: `published_study`
- Window: 2026-12-02 .. 2026-12-04
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/02..2026/12/02]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/03..2026/12/03]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/04..2026/12/04]`
- Canary (wide window, same syntax): 4572
- Duplicates: 0 cross-provider/in-provider, 20 already seen in earlier runs
- Rejected: not_relevant x18, out_of_scope x1
- Deferred: no_usable_abstract x3

## Accepted this run (staging only)

- `SRC-398` [ongoing_trial] Validation of Endoscopic Scoring Systems in Inflammatory Bowel Disease: A Prospective Cohort Study
- `SRC-399` [ongoing_trial] Development of Novel Fecal Microbial Biomarkers for Inflammatory Bowel Disease
- `SRC-400` [ongoing_trial] A Phase 2, Multicenter, Randomized, Double-Blind, Active-Controlled Study of LY4268989 (MORF-057) Co-Administered With Mirikizumab in Adults With Moderately to Severely Active Ulcerative Colitis
- `SRC-401` [ongoing_trial] A Phase III Randomized Double-Blind Multi-Center Treat-Through Study to Evaluate the Pharmacokinetics, Safety and Efficacy of Induction and Maintenance Therapy With Afimkibart (RO7790121) in Children Aged 2 - 17 Years With Moderately to Severely Active Ulcerative Colitis
- `SRC-402` [ongoing_trial] Clinical Study to Evaluate Safety and Efficacy of Rupatadine as Adjunct Therapy in Patients With Ulcerative Colitis
- `SRC-403` [ongoing_trial] Prospective Observational Study Of Upadacitinib in Ulcerative Colitis in China
- `SRC-404` [ongoing_trial] A Phase 2 Platform Basket Study Evaluating Advanced Therapies in Subjects With Moderately to Severely Active Crohn's Disease or Ulcerative Colitis
- `SRC-405` [ongoing_trial] A PHASE 2 OPEN-LABEL, SINGLE ARM STUDY TO EVALUATE THE EFFICACY, PHARMACOKINETICS, AND SAFETY OF ETRASIMOD IN PEDIATRIC PARTICIPANTS WITH MODERATELY TO SEVERELY ACTIVE ULCERATIVE COLITIS
- `SRC-406` [published_study] Infliximab versus vedolizumab after failure of a first anti-TNF agent for moderate-to-severe ulcerative colitis (EFFICACI): a multicentre, double-blind, randomised controlled trial
- `SRC-407` [published_study] TRIOCOL - The study of health-related quality of life, function and satisfaction in patients with ulcerative colitis choosing continued advanced medical therapy or colectomy after failing previous advanced medical therapies: Study protocol
- `SRC-408` [published_study] Magnetically Anchored, Enzyme- and NIR-Responsive 3D-Printed Oral Platform for Colon-Retentive Therapy of Ulcerative Colitis
- `SRC-409` [published_study] Exploring the relevance of the matrix metalloproteinase family in ulcerative colitis patients
- `SRC-410` [published_study] Clinical Efficacy, Treatment Persistence, and the Role of Clinical Decision Support Tools in Vedolizumab and Ustekinumab for Inflammatory Bowel Disease
- `SRC-411` [published_study] Real-world vedolizumab trough levels sustain long-term residual regulatory T cell homing in a tertiary center cohort
- `SRC-412` [published_study] Trained myeloid immunity and neutrophil effector programs in periodontitis and ulcerative colitis: a proposed connection
- `SRC-413` [published_study] Neutrophil percentage to albumin ratio and fecal calprotectin for distinguishing established inflammatory bowel disease from healthy controls
- `SRC-414` [published_study] Successful Long-Term Vancomycin Therapy in an Adult With Primary Sclerosing Cholangitis
- `SRC-415` [published_study] Anti-tumour necrosis factor treatment durability in paediatric and adult patients with inflammatory bowel disease
- `SRC-416` [published_study] Regulome-guided drug repurposing identifies a losartan-tacrolimus combination for ulcerative colitis: from in silico ceRNA networks to exploratory in vivo outcomes
- `SRC-417` [published_study] Concomitant CMV colitis in patients with moderate to severe ulcerative colitis admitted to a tertiary hospital in Iran: a retrospective study of frequency, risk factors, and subsequent clinical outcome
- `SRC-418` [published_study] Circulating sex hormone-related biomarkers and risk of inflammatory bowel disease: a prospective cohort study in the UK Biobank
- `SRC-419` [published_study] Goblet cell heterogeneity and plasticity in ulcerative colitis: implications for mucus barrier reconstitution
