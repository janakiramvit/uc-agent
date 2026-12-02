# UC evidence discovery - daily report 2026-12-02

Run `uc-exp-85d02b7e9648` - https://github.com/janakiramvit/uc-agent/actions/runs/46879752827

> Discovery and staging only. Nothing here is approved, published or promoted; every new record is `pending_clinical_review` and every claim needs full-text verification.

## Alerts

- **ERROR** `PROVIDER_FAILURE` (europepmc): europepmc: HTTPError
- **WARNING** `ACCESS_LIMITED` (aga): gastro.org: robots.txt disallows automated access to /guidelines/; covered via other channel only
- **WARNING** `ACCESS_LIMITED` (ecco): www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients); covered via other channel only
- **INFO** `NO_NEW_RECORDS` (acg): provider healthy (wide-window canary returned 7); no new matching records in 2026-11-30 .. 2026-12-02
- **INFO** `NO_NEW_RECORDS` (aga): provider healthy (wide-window canary returned 11); no new matching records in 2026-11-30 .. 2026-12-02
- **INFO** `NO_NEW_RECORDS` (bsg): provider healthy (wide-window canary returned 6); no new matching records in 2026-11-30 .. 2026-12-02
- **INFO** `NO_NEW_RECORDS` (ecco): provider healthy (wide-window canary returned 8); no new matching records in 2026-11-30 .. 2026-12-02
- **INFO** `NO_NEW_RECORDS` (nice): provider healthy (wide-window canary returned 2); no new matching records in 2026-11-30 .. 2026-12-02

## Provider health

| Provider | Type | Status | Window | Searches | Hits | Returned | Screened | Dupes | Rejected | Deferred | Accepted | Claims | Cutoff advanced |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Europe PMC | published_study | **FAILED** | 2026-11-22 .. 2026-12-02 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no |
| PubMed/MEDLINE | published_study | **OK** | 2026-11-30 .. 2026-12-02 | 6 | 40 | 40 | 40 | 14 | 10 | 2 | 14 | 11 | yes |
| ClinicalTrials.gov | ongoing_trial | **OK** | 2026-11-30 .. 2026-12-02 | 3 | 10 | 10 | 10 | 3 | 0 | 0 | 7 | 0 | yes |
| AGA guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-11-30 .. 2026-12-02 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ACG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-11-30 .. 2026-12-02 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ECCO guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-11-30 .. 2026-12-02 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| NICE guidance | clinical_guideline | **NO NEW RECORDS** | 2026-11-30 .. 2026-12-02 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| BSG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-11-30 .. 2026-12-02 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| **All** | | | | 26 | | 50 | 50 | 17 | 10 | 2 | 21 | 11 | |

## Per-provider detail

### Europe PMC

- Status: **FAILED**; evidence type: `published_study`
- Window: 2026-11-22 .. 2026-12-02; catching up 2 missed day(s)
- Error: europepmc: HTTPError

### PubMed/MEDLINE

- Status: **OK**; evidence type: `published_study`
- Window: 2026-11-30 .. 2026-12-02
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/11/30..2026/11/30]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/01..2026/12/01]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/02..2026/12/02]`
- Canary (wide window, same syntax): 4548
- Duplicates: 0 cross-provider/in-provider, 14 already seen in earlier runs
- Rejected: not_relevant x10
- Deferred: no_usable_abstract x2

### ClinicalTrials.gov

- Status: **OK**; evidence type: `ongoing_trial`
- Window: 2026-11-30 .. 2026-12-02
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-11-30,2026-11-30]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-01,2026-12-01]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-02,2026-12-02]`
- Canary (wide window, same syntax): 545
- Duplicates: 0 cross-provider/in-provider, 3 already seen in earlier runs

### AGA guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-11-30 .. 2026-12-02
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/11/30..2026/11/30]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/01..2026/12/01]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/02..2026/12/02]`
- Canary (wide window, same syntax): 11
- Zero-result reason: provider healthy (wide-window canary returned 11); no new matching records in 2026-11-30 .. 2026-12-02
- Access limitation: gastro.org: robots.txt disallows automated access to /guidelines/

### ACG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-11-30 .. 2026-12-02
- Query (this provider's own syntax): `site:gi.org (robots-permitting listing; window 2026-11-30..2026-12-02) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/11/30..2026/11/30]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/01..2026/12/01]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/02..2026/12/02]`
- Canary (wide window, same syntax): 7
- Zero-result reason: provider healthy (wide-window canary returned 7); no new matching records in 2026-11-30 .. 2026-12-02

### ECCO guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-11-30 .. 2026-12-02
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/11/30..2026/11/30]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/01..2026/12/01]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/02..2026/12/02]`
- Canary (wide window, same syntax): 8
- Zero-result reason: provider healthy (wide-window canary returned 8); no new matching records in 2026-11-30 .. 2026-12-02
- Access limitation: www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients)

### NICE guidance

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-11-30 .. 2026-12-02
- Query (this provider's own syntax): `site:www.nice.org.uk (robots-permitting listing; window 2026-11-30..2026-12-02)`
- Canary (wide window, same syntax): 2
- Zero-result reason: provider healthy (wide-window canary returned 2); no new matching records in 2026-11-30 .. 2026-12-02

### BSG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-11-30 .. 2026-12-02
- Query (this provider's own syntax): `site:www.bsg.org.uk (robots-permitting listing; window 2026-11-30..2026-12-02) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/11/30..2026/11/30]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/01..2026/12/01]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/02..2026/12/02]`
- Canary (wide window, same syntax): 6
- Zero-result reason: provider healthy (wide-window canary returned 6); no new matching records in 2026-11-30 .. 2026-12-02

## Accepted this run (staging only)

- `SRC-359` [published_study] Treatment targets in moderately-to-severely active ulcerative colitis (VERDICT): a phase 4, randomised controlled trial
- `SRC-360` [ongoing_trial] Development and External Validation of a Machine Learning Model for Pre-Endoscopic Prediction of Montreal Disease Extent (E1/E2/E3) in Ulcerative Colitis
- `SRC-361` [ongoing_trial] CNTO1959ISD3001: A Phase 3, Multicenter, Open-label, Basket, Long-term Extension Study to Evaluate the Safety of Guselkumab in Pediatric Participants With Crohn's Disease, Ulcerative Colitis, or Juvenile Psoriatic Arthritis
- `SRC-362` [ongoing_trial] Formula-to-Syndrome Effect and Pharmacomicrobiomics Mechanism of Colon Delivery of Baitouweng Decoction for Treating Large Intestine Damp-heat Syndrome of Ulcerative Colitis
- `SRC-363` [ongoing_trial] 78934804UCO3001: A Phase 3 Randomized, Double-blind, and Active Controlled, Multicenter Study to Evaluate the Efficacy and Safety of JNJ-78934804 in Participants With Moderately to Severely Active Ulcerative Colitis
- `SRC-364` [ongoing_trial] Prospective Study of the Natural History, Immunological and Genetic Characteristics of Preclinical Inflammatory Bowel Disease
- `SRC-365` [ongoing_trial] Real-world Observational Study of Guselkumab Persistence in Patients With Crohn's Disease and Ulcerative Colitis
- `SRC-366` [ongoing_trial] A Novel Simplified Endoscopic Score aiMed at Evaluating Ulcerative cOlitis Activity Through TXI, RDI and NBI Vascular Assessment and at prEdicting Clinical Outcome and Its Applicability in an arTificial Intelligence System: the MONET Study
- `SRC-367` [published_study] [Curcumin promotes intestinal barrier repair in mice with ulcerative colitis by regulating gut microbiota and tryptophan metabolism]
- `SRC-368` [published_study] GPR91 activates Src-HIF-1α signaling to promote glycolytic metabolism of macrophages in mice with ulcerative colitis
- `SRC-369` [published_study] MR1-dependent activation of non-MAIT T cells in ulcerative colitis
- `SRC-370` [published_study] Epidemiology of Inflammatory Bowel Disease in Slovenia: An Update From Ur-Care Registry
- `SRC-371` [published_study] Pre-Treatment Histopathological Features Are Associated with Ustekinumab Efficacy in Ulcerative Colitis: A Retrospective Pilot Study
- `SRC-372` [published_study] Stage-specific IgA/IgG plasma cell patterns in ulcerative colitis rectal mucosa: An exploratory pilot study
- `SRC-373` [published_study] Prevalence and Impact of Malnutrition on Outcomes in Inflammatory Bowel Disease: Insights From a Global Cohort Study
- `SRC-374` [published_study] Pythium insidiosum ulcerative colitis in a cat
- `SRC-375` [published_study] Non-invasive monitoring in inflammatory bowel disease
- `SRC-376` [published_study] Molecular and risk stratification in inflammatory bowel diseases: from biomarkers to precision medicine
- `SRC-377` [published_study] Advanced combination treatment and selected emerging therapeutic strategies in inflammatory bowel disease
- `SRC-378` [published_study] Target-driven management in inflammatory bowel disease: how deep should disease control go?
- `SRC-379` [published_study] Building evidence on the association between hair micronutrient concentrations and disease activity in ulcerative colitis through hair trace element profiling: an exploratory analysis
