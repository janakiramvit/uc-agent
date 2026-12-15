# UC evidence discovery - daily report 2026-12-15

Run `uc-exp-1b1ddced1718` - https://github.com/janakiramvit/uc-agent/actions/runs/49527060454

> Discovery and staging only. Nothing here is approved, published or promoted; every new record is `pending_clinical_review` and every claim needs full-text verification.

## Alerts

- **ERROR** `PROVIDER_FAILURE` (europepmc): europepmc: HTTPError
- **ERROR** `REPEATED_PROVIDER_FAILURE` (europepmc): 6 consecutive failed runs
- **WARNING** `ACCESS_LIMITED` (aga): gastro.org: robots.txt disallows automated access to /guidelines/; covered via other channel only
- **WARNING** `ACCESS_LIMITED` (ecco): www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients); covered via other channel only
- **INFO** `NO_NEW_RECORDS` (acg): provider healthy (wide-window canary returned 7); no new matching records in 2026-12-13 .. 2026-12-15
- **INFO** `NO_NEW_RECORDS` (aga): provider healthy (wide-window canary returned 11); no new matching records in 2026-12-12 .. 2026-12-15
- **INFO** `NO_NEW_RECORDS` (bsg): provider healthy (wide-window canary returned 6); no new matching records in 2026-12-13 .. 2026-12-15
- **INFO** `NO_NEW_RECORDS` (ecco): provider healthy (wide-window canary returned 8); no new matching records in 2026-12-13 .. 2026-12-15
- **INFO** `NO_NEW_RECORDS` (nice): provider healthy (wide-window canary returned 2); no new matching records in 2026-12-13 .. 2026-12-15

## Provider health

| Provider | Type | Status | Window | Searches | Hits | Returned | Screened | Dupes | Rejected | Deferred | Accepted | Claims | Cutoff advanced |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ECCO guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-13 .. 2026-12-15 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| NICE guidance | clinical_guideline | **NO NEW RECORDS** | 2026-12-13 .. 2026-12-15 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| BSG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-13 .. 2026-12-15 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| Europe PMC | published_study | **FAILED** | 2026-12-02 .. 2026-12-15 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no |
| PubMed/MEDLINE | published_study | **OK** | 2026-12-12 .. 2026-12-15 | 7 | 49 | 49 | 49 | 21 | 12 | 4 | 12 | 31 | yes |
| ClinicalTrials.gov | ongoing_trial | **OK** | 2026-12-12 .. 2026-12-15 | 4 | 3 | 3 | 3 | 0 | 0 | 0 | 3 | 0 | yes |
| AGA guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-12 .. 2026-12-15 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ACG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-13 .. 2026-12-15 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| **All** | | | | 29 | | 52 | 52 | 21 | 12 | 4 | 15 | 31 | |

## Per-provider detail

### ECCO guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-13 .. 2026-12-15
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/13..2026/12/13]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/14..2026/12/14]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/15..2026/12/15]`
- Canary (wide window, same syntax): 8
- Zero-result reason: provider healthy (wide-window canary returned 8); no new matching records in 2026-12-13 .. 2026-12-15
- Access limitation: www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients)

### NICE guidance

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-13 .. 2026-12-15
- Query (this provider's own syntax): `site:www.nice.org.uk (robots-permitting listing; window 2026-12-13..2026-12-15)`
- Canary (wide window, same syntax): 2
- Zero-result reason: provider healthy (wide-window canary returned 2); no new matching records in 2026-12-13 .. 2026-12-15

### BSG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-13 .. 2026-12-15
- Query (this provider's own syntax): `site:www.bsg.org.uk (robots-permitting listing; window 2026-12-13..2026-12-15) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/13..2026/12/13]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/14..2026/12/14]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/15..2026/12/15]`
- Canary (wide window, same syntax): 6
- Zero-result reason: provider healthy (wide-window canary returned 6); no new matching records in 2026-12-13 .. 2026-12-15

### Europe PMC

- Status: **FAILED**; evidence type: `published_study`
- Window: 2026-12-02 .. 2026-12-15; catching up 5 missed day(s)
- Error: europepmc: HTTPError

### PubMed/MEDLINE

- Status: **OK**; evidence type: `published_study`
- Window: 2026-12-12 .. 2026-12-15; catching up 1 missed day(s)
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/12..2026/12/12]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/13..2026/12/13]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/14..2026/12/14]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/15..2026/12/15]`
- Canary (wide window, same syntax): 4569
- Duplicates: 0 cross-provider/in-provider, 21 already seen in earlier runs
- Rejected: not_relevant x11, out_of_scope x1
- Deferred: no_usable_abstract x4

### ClinicalTrials.gov

- Status: **OK**; evidence type: `ongoing_trial`
- Window: 2026-12-12 .. 2026-12-15; catching up 1 missed day(s)
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-12,2026-12-12]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-13,2026-12-13]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-14,2026-12-14]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-15,2026-12-15]`
- Canary (wide window, same syntax): 553

### AGA guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-12 .. 2026-12-15; catching up 1 missed day(s)
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/12..2026/12/12]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/13..2026/12/13]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/14..2026/12/14]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/15..2026/12/15]`
- Canary (wide window, same syntax): 11
- Zero-result reason: provider healthy (wide-window canary returned 11); no new matching records in 2026-12-12 .. 2026-12-15
- Access limitation: gastro.org: robots.txt disallows automated access to /guidelines/

### ACG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-13 .. 2026-12-15
- Query (this provider's own syntax): `site:gi.org (robots-permitting listing; window 2026-12-13..2026-12-15) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/13..2026/12/13]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/14..2026/12/14]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/15..2026/12/15]`
- Canary (wide window, same syntax): 7
- Zero-result reason: provider healthy (wide-window canary returned 7); no new matching records in 2026-12-13 .. 2026-12-15

## Accepted this run (staging only)

- `SRC-520` [ongoing_trial] An International, Multicentre Clinical Study to Evaluate the Mechanism of Action of Granulocyte and Monocyte Apheresis (GMA) With Adacolumn® in Combination With Infliximab or Vedolizumab in Patients Diagnosed With Active Ulcerative Colitis Using Single-cell Transcriptomic Profiling in Peripheral Blood and Colonic Tissue. MOSAIC
- `SRC-521` [ongoing_trial] Telehealth Music Therapy for Adults With an Autoimmune Disease and a Depressive Disorder: An Intervention Development Study
- `SRC-522` [ongoing_trial] A Phase III, Multicenter, Double-Blind, Placebo-Controlled, Re-randomized Study To Assess the Efficacy and Safety With Hemay005 Tablets in Chinese Patients With Moderately to Severely Active Ulcerative Colitis
- `SRC-523` [published_study] Improvement of Acute Gastritis Associated With Ulcerative Colitis During Tacrolimus Therapy: A Case Report
- `SRC-524` [published_study] Glabridin from Gegen Qinlian decoction alleviates ulcerative colitis by targeting PAD4 to inhibit protein citrullination and B cell activation
- `SRC-525` [published_study] Impact of an induction regimen of infliximab for acute-severe steroid-refractory ulcerative colitis treatment on colectomy rates: A propensity score analysis from the ENEIDA registry
- `SRC-526` [published_study] A narrative review of evidence for ketogenic diets and ketone body supplementation in inflammatory bowel disease
- `SRC-527` [published_study] Formulated compound oligosaccharides ameliorate DSS-induced ulcerative colitis in mice via regulating the gut microbiota and bile acid metabolism
- `SRC-528` [published_study] Systemic Inflammation and Anemia in Inflammatory Bowel Disease: Frequency and Co-occurrence
- `SRC-529` [published_study] Combining immunomodulators with biologic therapies vs. biologic monotherapy in patients with inflammatory bowel diseases: Target trial emulations
- `SRC-530` [published_study] UC-INCREASE: multicentre observational study evaluating the effectiveness of different mesalazine doses and formulations in patients with ulcerative colitis in daily clinical practice
- `SRC-531` [published_study] Distribution of inflammation independently influences fecal calprotectin levels in ulcerative colitis: beyond endoscopic severity and disease extent
- `SRC-532` [published_study] Upadacitinib as rescue and sequential rescue therapy for acute severe ulcerative colitis: An observational cohort study
- `SRC-533` [published_study] Upadacitinib as Upfront versus Rescue Therapy for Acute Severe Ulcerative Colitis: A Nationwide Multicenter Retrospective Cohort Study
- `SRC-534` [published_study] A causal machine learning framework for treatment personalization in clinical trials: application to ulcerative colitis
