# UC evidence discovery - daily report 2026-12-16

Run `uc-exp-1e14bcbaf97c` - https://github.com/janakiramvit/uc-agent/actions/runs/49916605077

> Discovery and staging only. Nothing here is approved, published or promoted; every new record is `pending_clinical_review` and every claim needs full-text verification.

## Alerts

- **ERROR** `PROVIDER_FAILURE` (europepmc): europepmc: HTTPError
- **ERROR** `REPEATED_PROVIDER_FAILURE` (europepmc): 8 consecutive failed runs
- **WARNING** `ACCESS_LIMITED` (aga): gastro.org: robots.txt disallows automated access to /guidelines/; covered via other channel only
- **WARNING** `ACCESS_LIMITED` (ecco): www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients); covered via other channel only
- **INFO** `NO_NEW_RECORDS` (acg): provider healthy (wide-window canary returned 7); no new matching records in 2026-12-15 .. 2026-12-16
- **INFO** `NO_NEW_RECORDS` (aga): provider healthy (wide-window canary returned 11); no new matching records in 2026-12-15 .. 2026-12-16
- **INFO** `NO_NEW_RECORDS` (bsg): provider healthy (wide-window canary returned 6); no new matching records in 2026-12-15 .. 2026-12-16
- **INFO** `NO_NEW_RECORDS` (ecco): provider healthy (wide-window canary returned 8); no new matching records in 2026-12-15 .. 2026-12-16
- **INFO** `NO_NEW_RECORDS` (nice): provider healthy (wide-window canary returned 2); no new matching records in 2026-12-15 .. 2026-12-16

## Provider health

| Provider | Type | Status | Window | Searches | Hits | Returned | Screened | Dupes | Rejected | Deferred | Accepted | Claims | Cutoff advanced |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NICE guidance | clinical_guideline | **NO NEW RECORDS** | 2026-12-15 .. 2026-12-16 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no |
| BSG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-15 .. 2026-12-16 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no |
| Europe PMC | published_study | **FAILED** | 2026-12-02 .. 2026-12-15 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no |
| PubMed/MEDLINE | published_study | **OK** | 2026-12-15 .. 2026-12-16 | 4 | 18 | 18 | 18 | 5 | 4 | 2 | 7 | 11 | no |
| ClinicalTrials.gov | ongoing_trial | **OK** | 2026-12-15 .. 2026-12-16 | 2 | 10 | 10 | 10 | 9 | 0 | 0 | 1 | 0 | no |
| AGA guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-15 .. 2026-12-16 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no |
| ACG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-15 .. 2026-12-16 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no |
| ECCO guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-15 .. 2026-12-16 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no |
| **All** | | | | 19 | | 28 | 28 | 14 | 4 | 2 | 8 | 11 | |

## Per-provider detail

### NICE guidance

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-15 .. 2026-12-16
- Query (this provider's own syntax): `site:www.nice.org.uk (robots-permitting listing; window 2026-12-15..2026-12-16)`
- Canary (wide window, same syntax): 2
- Zero-result reason: provider healthy (wide-window canary returned 2); no new matching records in 2026-12-15 .. 2026-12-16

### BSG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-15 .. 2026-12-16
- Query (this provider's own syntax): `site:www.bsg.org.uk (robots-permitting listing; window 2026-12-15..2026-12-16) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/15..2026/12/15]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/16..2026/12/16]`
- Canary (wide window, same syntax): 6
- Zero-result reason: provider healthy (wide-window canary returned 6); no new matching records in 2026-12-15 .. 2026-12-16

### Europe PMC

- Status: **FAILED**; evidence type: `published_study`
- Window: 2026-12-02 .. 2026-12-15; catching up 6 missed day(s); gap longer than the catch-up slice; continues next run
- Error: europepmc: HTTPError

### PubMed/MEDLINE

- Status: **OK**; evidence type: `published_study`
- Window: 2026-12-15 .. 2026-12-16
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/15..2026/12/15]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/16..2026/12/16]`
- Canary (wide window, same syntax): 4569
- Duplicates: 0 cross-provider/in-provider, 5 already seen in earlier runs
- Rejected: not_relevant x4
- Deferred: no_usable_abstract x2

### ClinicalTrials.gov

- Status: **OK**; evidence type: `ongoing_trial`
- Window: 2026-12-15 .. 2026-12-16
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-15,2026-12-15]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-16,2026-12-16]`
- Canary (wide window, same syntax): 556
- Duplicates: 0 cross-provider/in-provider, 9 already seen in earlier runs

### AGA guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-15 .. 2026-12-16
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/15..2026/12/15]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/16..2026/12/16]`
- Canary (wide window, same syntax): 11
- Zero-result reason: provider healthy (wide-window canary returned 11); no new matching records in 2026-12-15 .. 2026-12-16
- Access limitation: gastro.org: robots.txt disallows automated access to /guidelines/

### ACG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-15 .. 2026-12-16
- Query (this provider's own syntax): `site:gi.org (robots-permitting listing; window 2026-12-15..2026-12-16) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/15..2026/12/15]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/16..2026/12/16]`
- Canary (wide window, same syntax): 7
- Zero-result reason: provider healthy (wide-window canary returned 7); no new matching records in 2026-12-15 .. 2026-12-16

### ECCO guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-15 .. 2026-12-16
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/15..2026/12/15]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/16..2026/12/16]`
- Canary (wide window, same syntax): 8
- Zero-result reason: provider healthy (wide-window canary returned 8); no new matching records in 2026-12-15 .. 2026-12-16
- Access limitation: www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients)

## Accepted this run (staging only)

- `SRC-547` [published_study] The Association of Inflammatory Bowel Disease and Cardiovascular Outcomes in Patients With Arrhythmias: A Retrospective Cross-Sectional Analysis
- `SRC-548` [published_study] Green-synthesized nanomaterials for ulcerative colitis: therapeutic mechanisms, drug delivery opportunities, and translational perspectives
- `SRC-549` [published_study] Residual proctosigmoiditis in pediatric patients with treated ulcerative colitis
- `SRC-550` [ongoing_trial] A Phase 1b Platform, Interventional Biomarker Study of Targeted Advanced Therapies for the Treatment of Adult Subjects With Moderately to Severely Active Ulcerative Colitis
- `SRC-551` [published_study] Incidental Postoperative Iatrogenic Colorectal Kaposi Sarcoma in a Patient Receiving Chronic Immunosuppressive Therapy for Refractory Ulcerative Colitis: A Case Report and Review of the Literature
- `SRC-552` [published_study] Understanding subcutaneous vedolizumab for inflammatory bowel diseases: a plain language summary of real-world studies
- `SRC-553` [published_study] Drug retention for advanced therapies for patients with ulcerative colitis and Crohn's disease - a retrospective single center cohort study
- `SRC-554` [published_study] Subcutaneous infliximab for inflammatory bowel disease: Clinical evidence, pharmacokinetics, and implementation challenges
