# UC evidence discovery - daily report 2026-12-11

Run `uc-exp-87e69f51ea29` - https://github.com/janakiramvit/uc-agent/actions/runs/48732649006

> Discovery and staging only. Nothing here is approved, published or promoted; every new record is `pending_clinical_review` and every claim needs full-text verification.

## Alerts

- **ERROR** `PROVIDER_FAILURE` (europepmc): europepmc: HTTPError
- **WARNING** `ACCESS_LIMITED` (aga): gastro.org: robots.txt disallows automated access to /guidelines/; covered via other channel only
- **WARNING** `ACCESS_LIMITED` (ecco): www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients); covered via other channel only
- **INFO** `NO_NEW_RECORDS` (acg): provider healthy (wide-window canary returned 7); no new matching records in 2026-12-09 .. 2026-12-11
- **INFO** `NO_NEW_RECORDS` (aga): provider healthy (wide-window canary returned 11); no new matching records in 2026-12-09 .. 2026-12-11
- **INFO** `NO_NEW_RECORDS` (bsg): provider healthy (wide-window canary returned 6); no new matching records in 2026-12-09 .. 2026-12-11
- **INFO** `NO_NEW_RECORDS` (ecco): provider healthy (wide-window canary returned 8); no new matching records in 2026-12-09 .. 2026-12-11
- **INFO** `NO_NEW_RECORDS` (nice): provider healthy (wide-window canary returned 2); no new matching records in 2026-12-09 .. 2026-12-11

## Provider health

| Provider | Type | Status | Window | Searches | Hits | Returned | Screened | Dupes | Rejected | Deferred | Accepted | Claims | Cutoff advanced |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| PubMed/MEDLINE | published_study | **OK** | 2026-12-09 .. 2026-12-11 | 5 | 43 | 43 | 43 | 17 | 8 | 1 | 17 | 22 | yes |
| ClinicalTrials.gov | ongoing_trial | **OK** | 2026-12-09 .. 2026-12-11 | 3 | 14 | 14 | 14 | 5 | 0 | 0 | 9 | 0 | yes |
| AGA guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-09 .. 2026-12-11 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ACG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-09 .. 2026-12-11 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ECCO guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-09 .. 2026-12-11 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| NICE guidance | clinical_guideline | **NO NEW RECORDS** | 2026-12-09 .. 2026-12-11 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| BSG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-09 .. 2026-12-11 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| Europe PMC | published_study | **FAILED** | 2026-12-02 .. 2026-12-11 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no |
| **All** | | | | 25 | | 57 | 57 | 22 | 8 | 1 | 26 | 22 | |

## Per-provider detail

### PubMed/MEDLINE

- Status: **OK**; evidence type: `published_study`
- Window: 2026-12-09 .. 2026-12-11
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/09..2026/12/09]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/10..2026/12/10]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/11..2026/12/11]`
- Canary (wide window, same syntax): 4567
- Duplicates: 0 cross-provider/in-provider, 17 already seen in earlier runs
- Rejected: not_relevant x7, out_of_scope x1
- Deferred: no_usable_abstract x1

### ClinicalTrials.gov

- Status: **OK**; evidence type: `ongoing_trial`
- Window: 2026-12-09 .. 2026-12-11
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-09,2026-12-09]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-10,2026-12-10]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-11,2026-12-11]`
- Canary (wide window, same syntax): 555
- Duplicates: 0 cross-provider/in-provider, 5 already seen in earlier runs

### AGA guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-09 .. 2026-12-11
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/09..2026/12/09]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/10..2026/12/10]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/11..2026/12/11]`
- Canary (wide window, same syntax): 11
- Zero-result reason: provider healthy (wide-window canary returned 11); no new matching records in 2026-12-09 .. 2026-12-11
- Access limitation: gastro.org: robots.txt disallows automated access to /guidelines/

### ACG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-09 .. 2026-12-11
- Query (this provider's own syntax): `site:gi.org (robots-permitting listing; window 2026-12-09..2026-12-11) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/09..2026/12/09]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/10..2026/12/10]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/11..2026/12/11]`
- Canary (wide window, same syntax): 7
- Zero-result reason: provider healthy (wide-window canary returned 7); no new matching records in 2026-12-09 .. 2026-12-11

### ECCO guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-09 .. 2026-12-11
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/09..2026/12/09]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/10..2026/12/10]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/11..2026/12/11]`
- Canary (wide window, same syntax): 8
- Zero-result reason: provider healthy (wide-window canary returned 8); no new matching records in 2026-12-09 .. 2026-12-11
- Access limitation: www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients)

### NICE guidance

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-09 .. 2026-12-11
- Query (this provider's own syntax): `site:www.nice.org.uk (robots-permitting listing; window 2026-12-09..2026-12-11)`
- Canary (wide window, same syntax): 2
- Zero-result reason: provider healthy (wide-window canary returned 2); no new matching records in 2026-12-09 .. 2026-12-11

### BSG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-09 .. 2026-12-11
- Query (this provider's own syntax): `site:www.bsg.org.uk (robots-permitting listing; window 2026-12-09..2026-12-11) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/09..2026/12/09]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/10..2026/12/10]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/11..2026/12/11]`
- Canary (wide window, same syntax): 6
- Zero-result reason: provider healthy (wide-window canary returned 6); no new matching records in 2026-12-09 .. 2026-12-11

### Europe PMC

- Status: **FAILED**; evidence type: `published_study`
- Window: 2026-12-02 .. 2026-12-11; catching up 1 missed day(s)
- Error: europepmc: HTTPError

## Accepted this run (staging only)

- `SRC-466` [ongoing_trial] A Phase 2, Randomized, Double-Blind, Placebo-Controlled, Parallel-Group Study to Evaluate the Efficacy and Safety of Two Dosing Regimens of Microbiota Therapeutic Therapy (MTT) in Adults With Active Ulcerative Colitis
- `SRC-467` [ongoing_trial] Pilot Study of a New Technique of Oral Fecal Transplantation Using Frozen Stool Capsules for the Maintenance Treatment of Pediatric Ulcerative Colitis.
- `SRC-468` [ongoing_trial] A Phase II/III, Randomised, Double-blind, Placebo-controlled Trial to Evaluate the Efficacy and Safety of Oral Controlled-Ileocolonic-Release Nicotinamide (CICR-NAM) for Induction and Maintenance Therapy in Patients With Mild to Moderately Active Ulcerative Colitis
- `SRC-469` [completed_trial_record] Global IBD Visualization of Epidemiology Studies (GIVES) in the 21st Century (GIVES-21)
- `SRC-470` [ongoing_trial] Faecal Microbiota Transplantation as an Adjunct to Standard Therapy in Acute and Chronic Ulcerative Colitis
- `SRC-471` [ongoing_trial] A Single and Repeat Dosing Study of the Safety, Drug Exposure, and Clinical Activity of R-3750 in Patients With Mild to Moderate Ulcerative Colitis
- `SRC-472` [ongoing_trial] An Open-label, Single-sequence Drug-drug Interaction Study to Investigate the Effects of Duvakitug on the Pharmacokinetics of Selected Cytochrome P450 Substrates in Adult Participants With Moderately to Severely Active Ulcerative Colitis or Crohn's Disease
- `SRC-473` [ongoing_trial] SHIFT-IBD: Switching to High-efficacy Anti-IL-23 Guselkumab in Ustekinumab-exposed Persons With Active IBD
- `SRC-474` [completed_trial_record] Development and External Validation of a Montreal Disease Extent Prediction Model for Ulcerative Colitis Incorporating Traditional Chinese Medicine Features
- `SRC-475` [published_study] Endocytoscopy Reflects Mucosal Cytokine Profiles and Identifies Molecular Remission in Ulcerative Colitis
- `SRC-476` [published_study] Eubiotic Gut Microbiota-Driven Colitis Resistance Recapitulates the Short-Chain Fatty Acid-Treg Axis of Human Ulcerative Colitis
- `SRC-477` [published_study] From bystander to core driver: multidimensional roles of inflammation-associated fibroblasts in the pathogenesis, progression, and treatment of ulcerative colitis
- `SRC-478` [published_study] The use of corticosteroids in the treatment of inflammatory bowel disease in older adults: balancing efficacy and toxicity
- `SRC-479` [published_study] Transperineal ultrasound for early identification of corticosteroid nonresponse in acute severe ulcerative colitis (TRANSPIRE): a prospective pilot study
- `SRC-480` [published_study] Composite autonomic symptom score-31 and tilt-test heart rate variability parameters as candidate markers of subclinical inflammation in clinically quiescent pediatric inflammatory bowel disease
- `SRC-481` [published_study] Etrasimod treatment of acute and chronic mouse model of eosinophilic esophagitis
- `SRC-482` [published_study] Psychological beliefs and treatment modalities drive medication adherence in inflammatory bowel disease: A cross-sectional study
- `SRC-483` [published_study] Meta-Analysis: Bayesian Treatment-Level Association Between Faecal Calprotectin Target Attainment and Endoscopic Outcomes in Ulcerative Colitis
- `SRC-484` [published_study] Development of inflammatory pouch disorders is correlated with inflammatory mesenteric macrophages producing high levels of calprotectin-potential for a prognostic biomarker
- `SRC-485` [published_study] Biopsychosocial predictors of gastrointestinal symptom persistence in irritable bowel syndrome and ulcerative colitis: Longitudinal findings from the SOMA.GUT-RCT
- `SRC-486` [published_study] Transition to subcutaneous vedolizumab is effective and safe in adults with inflammatory bowel disease who are in clinical remission, including those on dose-escalated intravenous vedolizumab: a prospective cohort study
- `SRC-487` [published_study] Rosa roxburghii Tratt alleviates DSS-induced colitis: gut microbiota and metabolic remodeling accompanied by TGR5/FXR restoration and NLRP3 inflammasome suppression
- `SRC-488` [published_study] Calcium sulphate dihydrate isolated from terra flava usta alleviates ulcerative colitis in mice via PI3K-akt signaling pathway and gut microbiota
- `SRC-489` [published_study] Effectiveness of filgotinib in severe refractory ulcerative colitis with coexisting polycythemia vera: a case report
- `SRC-490` [published_study] High Initial Mesalamine Dose is Associated with Early Discontinuation of Mesalamine Therapy in Patients with Ulcerative Colitis: A Nationwide Claims Database Study
- `SRC-491` [published_study] Catalytic nanozymes for ulcerative colitis: harnessing immune-redox crosstalk for mucosal healing and disease remission
