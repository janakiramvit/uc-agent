# UC evidence discovery - daily report 2026-12-10

Run `uc-exp-d10bcea5ebd8` - https://github.com/janakiramvit/uc-agent/actions/runs/48475713049

> Discovery and staging only. Nothing here is approved, published or promoted; every new record is `pending_clinical_review` and every claim needs full-text verification.

## Alerts

- **ERROR** `PROVIDER_FAILURE` (europepmc): europepmc: ReadTimeout
- **WARNING** `ACCESS_LIMITED` (aga): gastro.org: robots.txt disallows automated access to /guidelines/; covered via other channel only
- **WARNING** `ACCESS_LIMITED` (ecco): www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients); covered via other channel only
- **INFO** `NO_NEW_RECORDS` (acg): provider healthy (wide-window canary returned 7); no new matching records in 2026-12-08 .. 2026-12-10
- **INFO** `NO_NEW_RECORDS` (aga): provider healthy (wide-window canary returned 11); no new matching records in 2026-12-08 .. 2026-12-10
- **INFO** `NO_NEW_RECORDS` (bsg): provider healthy (wide-window canary returned 6); no new matching records in 2026-12-08 .. 2026-12-10
- **INFO** `NO_NEW_RECORDS` (ecco): provider healthy (wide-window canary returned 8); no new matching records in 2026-12-08 .. 2026-12-10
- **INFO** `NO_NEW_RECORDS` (nice): provider healthy (wide-window canary returned 2); no new matching records in 2026-12-08 .. 2026-12-10

## Provider health

| Provider | Type | Status | Window | Searches | Hits | Returned | Screened | Dupes | Rejected | Deferred | Accepted | Claims | Cutoff advanced |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Europe PMC | published_study | **FAILED** | 2026-12-02 .. 2026-12-10 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no |
| PubMed/MEDLINE | published_study | **OK** | 2026-12-08 .. 2026-12-10 | 5 | 28 | 28 | 28 | 9 | 6 | 0 | 13 | 20 | yes |
| ClinicalTrials.gov | ongoing_trial | **OK** | 2026-12-08 .. 2026-12-10 | 3 | 9 | 9 | 9 | 5 | 0 | 0 | 4 | 0 | yes |
| AGA guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-08 .. 2026-12-10 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ACG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-08 .. 2026-12-10 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ECCO guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-08 .. 2026-12-10 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| NICE guidance | clinical_guideline | **NO NEW RECORDS** | 2026-12-08 .. 2026-12-10 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| BSG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-08 .. 2026-12-10 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| **All** | | | | 25 | | 37 | 37 | 14 | 6 | 0 | 17 | 20 | |

## Per-provider detail

### Europe PMC

- Status: **FAILED**; evidence type: `published_study`
- Window: 2026-12-02 .. 2026-12-10
- Error: europepmc: ReadTimeout

### PubMed/MEDLINE

- Status: **OK**; evidence type: `published_study`
- Window: 2026-12-08 .. 2026-12-10
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/08..2026/12/08]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/09..2026/12/09]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/10..2026/12/10]`
- Canary (wide window, same syntax): 4558
- Duplicates: 0 cross-provider/in-provider, 9 already seen in earlier runs
- Rejected: not_relevant x6

### ClinicalTrials.gov

- Status: **OK**; evidence type: `ongoing_trial`
- Window: 2026-12-08 .. 2026-12-10
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-08,2026-12-08]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-09,2026-12-09]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-10,2026-12-10]`
- Canary (wide window, same syntax): 551
- Duplicates: 0 cross-provider/in-provider, 5 already seen in earlier runs

### AGA guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-08 .. 2026-12-10
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/08..2026/12/08]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/09..2026/12/09]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/10..2026/12/10]`
- Canary (wide window, same syntax): 11
- Zero-result reason: provider healthy (wide-window canary returned 11); no new matching records in 2026-12-08 .. 2026-12-10
- Access limitation: gastro.org: robots.txt disallows automated access to /guidelines/

### ACG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-08 .. 2026-12-10
- Query (this provider's own syntax): `site:gi.org (robots-permitting listing; window 2026-12-08..2026-12-10) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/08..2026/12/08]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/09..2026/12/09]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/10..2026/12/10]`
- Canary (wide window, same syntax): 7
- Zero-result reason: provider healthy (wide-window canary returned 7); no new matching records in 2026-12-08 .. 2026-12-10

### ECCO guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-08 .. 2026-12-10
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/08..2026/12/08]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/09..2026/12/09]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/10..2026/12/10]`
- Canary (wide window, same syntax): 8
- Zero-result reason: provider healthy (wide-window canary returned 8); no new matching records in 2026-12-08 .. 2026-12-10
- Access limitation: www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients)

### NICE guidance

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-08 .. 2026-12-10
- Query (this provider's own syntax): `site:www.nice.org.uk (robots-permitting listing; window 2026-12-08..2026-12-10)`
- Canary (wide window, same syntax): 2
- Zero-result reason: provider healthy (wide-window canary returned 2); no new matching records in 2026-12-08 .. 2026-12-10

### BSG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-08 .. 2026-12-10
- Query (this provider's own syntax): `site:www.bsg.org.uk (robots-permitting listing; window 2026-12-08..2026-12-10) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/08..2026/12/08]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/09..2026/12/09]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/10..2026/12/10]`
- Canary (wide window, same syntax): 6
- Zero-result reason: provider healthy (wide-window canary returned 6); no new matching records in 2026-12-08 .. 2026-12-10

## Accepted this run (staging only)

- `SRC-448` [ongoing_trial] Observational Study to Investigate the Safety and Effectiveness of Guselkumab in Patients With Moderately to Severely Active Crohn's Disease or Moderately to Severely Active Ulcerative Colitis in Korea
- `SRC-449` [completed_trial_record] Proactive Infliximab Optimization Using a Pharmacokinetic Dashboard Versus Standard of Care in Patients With Inflammatory Bowel Disease: The OPTIMIZE Trial
- `SRC-450` [completed_trial_record] Effectiveness and Safety of Mirikizumab in Patients With Moderate-to-severe Ulcerative Colitis: a Real-life Retrospective Multicenter Study
- `SRC-451` [completed_trial_record] Refining Clinical Practice in Ulcerative Colitis: The Prognostic Value of Histologic Remission - A Monocentric Retrospective Study
- `SRC-452` [published_study] Structural characterization of a novel fructan from Physalis angulata fruits and its amelioration of ulcerative colitis via the microbiota-N8-acetylspermidine-JAK2/STAT3 axis
- `SRC-453` [published_study] A colon-adhesive, pH-responsive polysaccharide/polyphenol coacervate for modulating the microbiota and immune-barrier axes in ulcerative colitis
- `SRC-454` [published_study] Upadacitinib in paediatric inflammatory bowel disease: evidence base, safety and clinical position
- `SRC-455` [published_study] Visceral hypersensitivity, urgency and persistent symptoms after mucosal healing in patients with ulcerative colitis: a study protocol for a prospective cohort study in Switzerland
- `SRC-456` [published_study] Dietary Interventions for the Treatment of Inflammatory Bowel Diseases: A 2026 Updated Systematic Review and Meta-analysis
- `SRC-457` [published_study] Infectious Complications of Advanced Therapies in Crohn's Disease and Ulcerative Colitis: Risk Assessment and Mitigation Strategies
- `SRC-458` [published_study] Readability of UK patient information resources for Crohn's disease and ulcerative colitis: a cross-sectional analysis
- `SRC-459` [published_study] Biointerface mineralization generates ultraresistant plant-derived exosome-like nanovesicles as oral biotherapeutics for ulcerative colitis
- `SRC-460` [published_study] High infliximab clearance spans moderately and severely active pediatric ulcerative colitis, signaling shared pharmacokinetic risk
- `SRC-461` [published_study] FPR1-induced NLRP3 phosphorylation promotes M1 macrophage polarization in ulcerative colitis
- `SRC-462` [published_study] Modified vacuum-assisted wound closure with mesh-mediated fascial traction and biologic sublay reinforcement for complex open abdomen closure: a case report
- `SRC-463` [published_study] Gut microbiota-mediated biosynthesis of 12-ketolithocholic acid alleviates ulcerative colitis through FXR-dependent ILC3 reprogramming during herbal intervention
- `SRC-464` [published_study] Genetics-informed transcriptomics links MAPKAPK2 to a recurrent mucosal integrity-to-remodeling continuum in ulcerative colitis
