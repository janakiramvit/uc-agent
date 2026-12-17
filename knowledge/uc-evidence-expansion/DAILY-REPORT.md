# UC evidence discovery - daily report 2026-12-17

Run `uc-exp-972f447ff9cf` - https://github.com/janakiramvit/uc-agent/actions/runs/50131050547

> Discovery and staging only. Nothing here is approved, published or promoted; every new record is `pending_clinical_review` and every claim needs full-text verification.

## Alerts

- **WARNING** `ACCESS_LIMITED` (aga): gastro.org: robots.txt disallows automated access to /guidelines/; covered via other channel only
- **WARNING** `ACCESS_LIMITED` (ecco): www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients); covered via other channel only
- **WARNING** `WINDOW_NOT_COMPLETE` (europepmc): window not fully retrieved/screened; the cutoff advanced only over complete days and the rest continues next run
- **INFO** `NO_NEW_RECORDS` (acg): provider healthy (wide-window canary returned 7); no new matching records in 2026-12-15 .. 2026-12-17
- **INFO** `NO_NEW_RECORDS` (aga): provider healthy (wide-window canary returned 11); no new matching records in 2026-12-15 .. 2026-12-17
- **INFO** `NO_NEW_RECORDS` (bsg): provider healthy (wide-window canary returned 6); no new matching records in 2026-12-15 .. 2026-12-17
- **INFO** `NO_NEW_RECORDS` (ecco): provider healthy (wide-window canary returned 8); no new matching records in 2026-12-15 .. 2026-12-17
- **INFO** `NO_NEW_RECORDS` (nice): provider healthy (wide-window canary returned 2); no new matching records in 2026-12-15 .. 2026-12-17

## Provider health

| Provider | Type | Status | Window | Searches | Hits | Returned | Screened | Dupes | Rejected | Deferred | Accepted | Claims | Cutoff advanced |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BSG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-15 .. 2026-12-17 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| Europe PMC | published_study | **PARTIAL** | 2026-12-02 .. 2026-12-15 | 37 | 479 | 479 | 369 | 207 | 140 | 42 | 0 | 0 | no |
| PubMed/MEDLINE | published_study | **OK** | 2026-12-15 .. 2026-12-17 | 6 | 33 | 33 | 31 | 16 | 3 | 2 | 12 | 12 | yes |
| ClinicalTrials.gov | ongoing_trial | **OK** | 2026-12-15 .. 2026-12-17 | 3 | 12 | 12 | 12 | 11 | 0 | 0 | 1 | 0 | yes |
| AGA guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-15 .. 2026-12-17 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ACG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-15 .. 2026-12-17 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ECCO guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-15 .. 2026-12-17 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| NICE guidance | clinical_guideline | **NO NEW RECORDS** | 2026-12-15 .. 2026-12-17 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| **All** | | | | 62 | | 524 | 412 | 234 | 143 | 44 | 13 | 12 | |

## Per-provider detail

### BSG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-15 .. 2026-12-17
- Query (this provider's own syntax): `site:www.bsg.org.uk (robots-permitting listing; window 2026-12-15..2026-12-17) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/15..2026/12/15]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/16..2026/12/16]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/17..2026/12/17]`
- Canary (wide window, same syntax): 6
- Zero-result reason: provider healthy (wide-window canary returned 6); no new matching records in 2026-12-15 .. 2026-12-17

### Europe PMC

- Status: **PARTIAL**; evidence type: `published_study`
- Window: 2026-12-02 .. 2026-12-15; catching up 7 missed day(s); gap longer than the catch-up slice; continues next run
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-02 TO 2026-12-02]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-03 TO 2026-12-03]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-04 TO 2026-12-04]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-05 TO 2026-12-05]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-06 TO 2026-12-06]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-07 TO 2026-12-07]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-08 TO 2026-12-08]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-09 TO 2026-12-09]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-10 TO 2026-12-10]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-11 TO 2026-12-11]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-12 TO 2026-12-12]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-13 TO 2026-12-13]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-14 TO 2026-12-14]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-15 TO 2026-12-15]) NOT SRC:PPR`
- Canary (wide window, same syntax): 15125
- Duplicates: 20 cross-provider/in-provider, 187 already seen in earlier runs
- Rejected: not_relevant x138, out_of_scope x2
- Deferred: missing_required_metadata x42

### PubMed/MEDLINE

- Status: **OK**; evidence type: `published_study`
- Window: 2026-12-15 .. 2026-12-17
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/15..2026/12/15]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/16..2026/12/16]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/17..2026/12/17]`
- Canary (wide window, same syntax): 4584
- Duplicates: 2 cross-provider/in-provider, 14 already seen in earlier runs
- Rejected: not_relevant x3
- Deferred: no_usable_abstract x2

### ClinicalTrials.gov

- Status: **OK**; evidence type: `ongoing_trial`
- Window: 2026-12-15 .. 2026-12-17
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-15,2026-12-15]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-16,2026-12-16]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-17,2026-12-17]`
- Canary (wide window, same syntax): 556
- Duplicates: 0 cross-provider/in-provider, 11 already seen in earlier runs

### AGA guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-15 .. 2026-12-17
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/15..2026/12/15]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/16..2026/12/16]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/17..2026/12/17]`
- Canary (wide window, same syntax): 11
- Zero-result reason: provider healthy (wide-window canary returned 11); no new matching records in 2026-12-15 .. 2026-12-17
- Access limitation: gastro.org: robots.txt disallows automated access to /guidelines/

### ACG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-15 .. 2026-12-17
- Query (this provider's own syntax): `site:gi.org (robots-permitting listing; window 2026-12-15..2026-12-17) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/15..2026/12/15]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/16..2026/12/16]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/17..2026/12/17]`
- Canary (wide window, same syntax): 7
- Zero-result reason: provider healthy (wide-window canary returned 7); no new matching records in 2026-12-15 .. 2026-12-17

### ECCO guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-15 .. 2026-12-17
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/15..2026/12/15]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/16..2026/12/16]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/17..2026/12/17]`
- Canary (wide window, same syntax): 8
- Zero-result reason: provider healthy (wide-window canary returned 8); no new matching records in 2026-12-15 .. 2026-12-17
- Access limitation: www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients)

### NICE guidance

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-15 .. 2026-12-17
- Query (this provider's own syntax): `site:www.nice.org.uk (robots-permitting listing; window 2026-12-15..2026-12-17)`
- Canary (wide window, same syntax): 2
- Zero-result reason: provider healthy (wide-window canary returned 2); no new matching records in 2026-12-15 .. 2026-12-17

## Accepted this run (staging only)

- `SRC-556` [published_study] Patient-derived pro-inflammatory Streptococcus mutans from ulcerative colitis oral cavity exacerbates intestinal inflammation through the gut microbiota-S-equol-ERβ axis
- `SRC-557` [published_study] Healthcare Resource Utilization and Medical Costs in Patients with Ulcerative Colitis on Advanced Therapies: A Retrospective Analysis of German Healthcare Claims Data
- `SRC-558` [published_study] IL-10 autoantibodies, HLA-DRB1*01:03, and clinical phenotype in inflammatory bowel disease: a genotype-immunotype-phenotype association study
- `SRC-559` [published_study] Evidence for treatment targets in ulcerative colitis: a systematic review and evidence map informing STRIDE-III
- `SRC-560` [published_study] Zinc gluconate supplementation improves zinc status but does not increase leukocyte metallothionein-1 (MT1G) gene expression in patients with ulcerative colitis: a non-randomized single-blind intervention study
- `SRC-561` [ongoing_trial] STOpping PPI Therapy in Inactive IBD Study (STOP-IT): A Feasibility Study
- `SRC-562` [published_study] Eudragit S100/RL100 pH-Responsive Nanoparticles of Etoricoxib: Exploring a Formulation Approach to the COX-2 Paradox in Ulcerative Colitis
- `SRC-563` [published_study] Attenuation of Ulcerative Colitis through Gut Microbiota Modulation and IL-6/STAT3 Signaling Inhibition by Probiotic Strains BLa80 and LRa05
- `SRC-564` [published_study] Carboxymethyl Chitosan-Procyanidin Nanoparticles Integrating Probiotic Delivery for Ulcerative Colitis Prevention
- `SRC-565` [published_study] Pharmacological Enhancement of MicroRNA-124 in Inflammatory Bowel Disease: The Emerging Role of Obefazimod
- `SRC-566` [published_study] Pharmacokinetics-based comprehensive strategy to identify bioactive components of Wuji Wan against ulcerative colitis
- `SRC-567` [published_study] Targeting the oral-gut microbiota-immune axis in inflammatory bowel disease: probiotics, prebiotics, synbiotics, and postbiotics
- `SRC-568` [published_study] Severe ulcerative colitis flare precipitating Guillain-Barré syndrome: a case report and literature review
