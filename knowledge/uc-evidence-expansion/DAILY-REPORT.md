# UC evidence discovery - daily report 2026-12-22

Run `uc-exp-4bf5096f5c30` - https://github.com/janakiramvit/uc-agent/actions/runs/51159280927

> Discovery and staging only. Nothing here is approved, published or promoted; every new record is `pending_clinical_review` and every claim needs full-text verification.

## Alerts

- **WARNING** `ACCESS_LIMITED` (aga): gastro.org: robots.txt disallows automated access to /guidelines/; covered via other channel only
- **WARNING** `ACCESS_LIMITED` (ecco): www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients); covered via other channel only
- **INFO** `NO_NEW_RECORDS` (acg): provider healthy (wide-window canary returned 7); no new matching records in 2026-12-20 .. 2026-12-22
- **INFO** `NO_NEW_RECORDS` (aga): provider healthy (wide-window canary returned 11); no new matching records in 2026-12-20 .. 2026-12-22
- **INFO** `NO_NEW_RECORDS` (ecco): provider healthy (wide-window canary returned 8); no new matching records in 2026-12-20 .. 2026-12-22
- **INFO** `NO_NEW_RECORDS` (nice): provider healthy (wide-window canary returned 2); no new matching records in 2026-12-20 .. 2026-12-22

## Provider health

| Provider | Type | Status | Window | Searches | Hits | Returned | Screened | Dupes | Rejected | Deferred | Accepted | Claims | Cutoff advanced |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ACG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-20 .. 2026-12-22 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ECCO guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-20 .. 2026-12-22 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| NICE guidance | clinical_guideline | **NO NEW RECORDS** | 2026-12-20 .. 2026-12-22 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| BSG guidelines | clinical_guideline | **OK** | 2026-12-20 .. 2026-12-22 | 4 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | yes |
| Europe PMC | published_study | **OK** | 2026-12-14 .. 2026-12-22 | 17 | 190 | 190 | 179 | 125 | 26 | 29 | 10 | 13 | yes |
| PubMed/MEDLINE | published_study | **OK** | 2026-12-20 .. 2026-12-22 | 6 | 27 | 27 | 7 | 20 | 3 | 0 | 4 | 6 | yes |
| ClinicalTrials.gov | ongoing_trial | **OK** | 2026-12-20 .. 2026-12-22 | 3 | 9 | 9 | 9 | 7 | 0 | 0 | 2 | 0 | yes |
| AGA guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-20 .. 2026-12-22 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| **All** | | | | 42 | | 227 | 196 | 153 | 29 | 29 | 16 | 19 | |

## Per-provider detail

### ACG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-20 .. 2026-12-22
- Query (this provider's own syntax): `site:gi.org (robots-permitting listing; window 2026-12-20..2026-12-22) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/20..2026/12/20]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/21..2026/12/21]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/22..2026/12/22]`
- Canary (wide window, same syntax): 7
- Zero-result reason: provider healthy (wide-window canary returned 7); no new matching records in 2026-12-20 .. 2026-12-22

### ECCO guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-20 .. 2026-12-22
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/20..2026/12/20]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/21..2026/12/21]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/22..2026/12/22]`
- Canary (wide window, same syntax): 8
- Zero-result reason: provider healthy (wide-window canary returned 8); no new matching records in 2026-12-20 .. 2026-12-22
- Access limitation: www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients)

### NICE guidance

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-20 .. 2026-12-22
- Query (this provider's own syntax): `site:www.nice.org.uk (robots-permitting listing; window 2026-12-20..2026-12-22)`
- Canary (wide window, same syntax): 2
- Zero-result reason: provider healthy (wide-window canary returned 2); no new matching records in 2026-12-20 .. 2026-12-22

### BSG guidelines

- Status: **OK**; evidence type: `clinical_guideline`
- Window: 2026-12-20 .. 2026-12-22
- Query (this provider's own syntax): `site:www.bsg.org.uk (robots-permitting listing; window 2026-12-20..2026-12-22) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/20..2026/12/20]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/21..2026/12/21]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/22..2026/12/22]`
- Duplicates: 0 cross-provider/in-provider, 1 already seen in earlier runs

### Europe PMC

- Status: **OK**; evidence type: `published_study`
- Window: 2026-12-14 .. 2026-12-22
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-14 TO 2026-12-14]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-15 TO 2026-12-15]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-16 TO 2026-12-16]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-17 TO 2026-12-17]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-18 TO 2026-12-18]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-19 TO 2026-12-19]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-20 TO 2026-12-20]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-21 TO 2026-12-21]) NOT SRC:PPR`
- Query (this provider's own syntax): `("ulcerative colitis" OR "colitis, ulcerative") AND (FIRST_IDATE:[2026-12-22 TO 2026-12-22]) NOT SRC:PPR`
- Canary (wide window, same syntax): 14795
- Duplicates: 11 cross-provider/in-provider, 114 already seen in earlier runs
- Rejected: not_relevant x26
- Deferred: missing_required_metadata x28, no_usable_abstract x1

### PubMed/MEDLINE

- Status: **OK**; evidence type: `published_study`
- Window: 2026-12-20 .. 2026-12-22
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/20..2026/12/20]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/21..2026/12/21]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/22..2026/12/22]`
- Canary (wide window, same syntax): 4566
- Duplicates: 20 cross-provider/in-provider, 0 already seen in earlier runs
- Rejected: not_relevant x2, out_of_scope x1

### ClinicalTrials.gov

- Status: **OK**; evidence type: `ongoing_trial`
- Window: 2026-12-20 .. 2026-12-22
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-20,2026-12-20]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-21,2026-12-21]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-22,2026-12-22]`
- Canary (wide window, same syntax): 557
- Duplicates: 0 cross-provider/in-provider, 7 already seen in earlier runs

### AGA guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-20 .. 2026-12-22
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/20..2026/12/20]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/21..2026/12/21]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/22..2026/12/22]`
- Canary (wide window, same syntax): 11
- Zero-result reason: provider healthy (wide-window canary returned 11); no new matching records in 2026-12-20 .. 2026-12-22
- Access limitation: gastro.org: robots.txt disallows automated access to /guidelines/

## Accepted this run (staging only)

- `SRC-600` [published_study] When inflammation meets dysmotility: Megacolon in ulcerative colitis and myotonic dystrophy
- `SRC-601` [published_study] Clinical factors associated with hospitalization costs in patients with active ulcerative colitis: a single-center retrospective study
- `SRC-602` [published_study] TAFRO syndrome arising in a patient with ulcerative colitis: a case suggesting immunological heterogeneity
- `SRC-603` [published_study] Microvascular flow imaging with MV-Flow outperforms color Doppler for identifying endoscopic remission in ulcerative colitis: FLOW trial
- `SRC-604` [ongoing_trial] A Double-blind, Randomized, Multicenter, Parallel, Placebo-controlled Clinical Study to Evaluate the Efficacy, Safety and Tolerability of Tacrolimus Lipid Suspension for Enema in Adult Subjects With Mild to Moderately Active Left-sided/Distal Ulcerative Colitis Who Had an Inadequate Response to the Treatment
- `SRC-605` [ongoing_trial] Aquamin® for Prevention of Ulcerative Colitis J-Pouch-associate Intestinal Inflammation
- `SRC-606` [published_study] Budd-chiari syndrome associated with cytomegalovirus colitis in a patient with ulcerative colitis: a case report
- `SRC-607` [published_study] Effectiveness and safety of etrasimod in moderate to severe ulcerative colitis: a retrospective observational pharmacological real-world multicenter Italian study
- `SRC-608` [published_study] Integrated genetic and single-cell analyses characterize genetic correlations and cellular contexts in ulcerative colitis and three psychiatric disorders
- `SRC-609` [published_study] Codonopsis Radix polysaccharide A attenuates macrophage inflammatory activation: Involvement of TREM-1 signaling and screening of CPA-derived oligosaccharide fractions
- `SRC-610` [published_study] Immunological pathogenesis of extraintestinal manifestations of ulcerative colitis: Focus on gut tissue-resident memory T cells
- `SRC-611` [published_study] Multi-omics analysis of shared genetic susceptibility between ulcerative colitis and multiple sclerosis highlights monocytes and JAK2
- `SRC-612` [published_study] Disrupted balance between microbial sulfur metabolism and host H<sub>2</sub>S detoxification proteins in pediatric ulcerative colitis
- `SRC-613` [published_study] Childhood Appendectomy and Subsequent Inflammatory Bowel Disease
- `SRC-614` [published_study] Management of ulcerative colitis after liver transplantation in patients with primary sclerosing cholangitis
- `SRC-615` [published_study] Ciclosporina oral como terapia de rescate en colitis ulcerosa crónica idiopática grave refractaria a esteroide intravenoso
