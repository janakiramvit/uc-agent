# UC evidence discovery - daily report 2026-12-13

Run `uc-exp-160e696902bb` - https://github.com/janakiramvit/uc-agent/actions/runs/49072041375

> Discovery and staging only. Nothing here is approved, published or promoted; every new record is `pending_clinical_review` and every claim needs full-text verification.

## Alerts

- **ERROR** `PROVIDER_FAILURE` (europepmc): europepmc: ReadTimeout
- **ERROR** `REPEATED_PROVIDER_FAILURE` (europepmc): 4 consecutive failed runs
- **WARNING** `ACCESS_LIMITED` (aga): gastro.org: robots.txt disallows automated access to /guidelines/; covered via other channel only
- **WARNING** `ACCESS_LIMITED` (ecco): www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients); covered via other channel only
- **INFO** `NO_NEW_RECORDS` (acg): provider healthy (wide-window canary returned 7); no new matching records in 2026-12-11 .. 2026-12-13
- **INFO** `NO_NEW_RECORDS` (aga): provider healthy (wide-window canary returned 11); no new matching records in 2026-12-11 .. 2026-12-13
- **INFO** `NO_NEW_RECORDS` (bsg): provider healthy (wide-window canary returned 6); no new matching records in 2026-12-11 .. 2026-12-13
- **INFO** `NO_NEW_RECORDS` (ecco): provider healthy (wide-window canary returned 8); no new matching records in 2026-12-11 .. 2026-12-13
- **INFO** `NO_NEW_RECORDS` (nice): provider healthy (wide-window canary returned 2); no new matching records in 2026-12-11 .. 2026-12-13

## Provider health

| Provider | Type | Status | Window | Searches | Hits | Returned | Screened | Dupes | Rejected | Deferred | Accepted | Claims | Cutoff advanced |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AGA guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-11 .. 2026-12-13 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ACG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-11 .. 2026-12-13 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| ECCO guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-11 .. 2026-12-13 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| NICE guidance | clinical_guideline | **NO NEW RECORDS** | 2026-12-11 .. 2026-12-13 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| BSG guidelines | clinical_guideline | **NO NEW RECORDS** | 2026-12-11 .. 2026-12-13 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | yes |
| Europe PMC | published_study | **FAILED** | 2026-12-02 .. 2026-12-13 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no |
| PubMed/MEDLINE | published_study | **OK** | 2026-12-11 .. 2026-12-13 | 5 | 39 | 39 | 39 | 17 | 11 | 0 | 11 | 12 | yes |
| ClinicalTrials.gov | ongoing_trial | **OK** | 2026-12-11 .. 2026-12-13 | 3 | 2 | 2 | 2 | 2 | 0 | 0 | 0 | 0 | yes |
| **All** | | | | 25 | | 41 | 41 | 19 | 11 | 0 | 11 | 12 | |

## Per-provider detail

### AGA guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-11 .. 2026-12-13
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/11..2026/12/11]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/12..2026/12/12]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND ("Gastroenterology"[ta] OR "Clin Gastroenterol Hepatol"[ta]) AND (AGA[tiab] OR "American Gastroenterological Association"[tiab]))  [edat 2026/12/13..2026/12/13]`
- Canary (wide window, same syntax): 11
- Zero-result reason: provider healthy (wide-window canary returned 11); no new matching records in 2026-12-11 .. 2026-12-13
- Access limitation: gastro.org: robots.txt disallows automated access to /guidelines/

### ACG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-11 .. 2026-12-13
- Query (this provider's own syntax): `site:gi.org (robots-permitting listing; window 2026-12-11..2026-12-13) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/11..2026/12/11]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/12..2026/12/12]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Am J Gastroenterol"[ta])  [edat 2026/12/13..2026/12/13]`
- Canary (wide window, same syntax): 7
- Zero-result reason: provider healthy (wide-window canary returned 7); no new matching records in 2026-12-11 .. 2026-12-13

### ECCO guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-11 .. 2026-12-13
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/11..2026/12/11]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/12..2026/12/12]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "J Crohns Colitis"[ta])  [edat 2026/12/13..2026/12/13]`
- Canary (wide window, same syntax): 8
- Zero-result reason: provider healthy (wide-window canary returned 8); no new matching records in 2026-12-11 .. 2026-12-13
- Access limitation: www.ecco-ibd.eu: robots.txt returned HTTP 403 (site refuses automated clients)

### NICE guidance

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-11 .. 2026-12-13
- Query (this provider's own syntax): `site:www.nice.org.uk (robots-permitting listing; window 2026-12-11..2026-12-13)`
- Canary (wide window, same syntax): 2
- Zero-result reason: provider healthy (wide-window canary returned 2); no new matching records in 2026-12-11 .. 2026-12-13

### BSG guidelines

- Status: **NO NEW RECORDS**; evidence type: `clinical_guideline`
- Window: 2026-12-11 .. 2026-12-13
- Query (this provider's own syntax): `site:www.bsg.org.uk (robots-permitting listing; window 2026-12-11..2026-12-13) | ("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/11..2026/12/11]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/12..2026/12/12]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms]) AND ((guideline[pt] OR "practice guideline"[pt] OR guideline[ti] OR consensus[ti] OR "clinical practice update"[ti] OR recommendations[ti]) AND "Gut"[ta] AND ("British Society of Gastroenterology"[tiab] OR BSG[tiab]))  [edat 2026/12/13..2026/12/13]`
- Canary (wide window, same syntax): 6
- Zero-result reason: provider healthy (wide-window canary returned 6); no new matching records in 2026-12-11 .. 2026-12-13

### Europe PMC

- Status: **FAILED**; evidence type: `published_study`
- Window: 2026-12-02 .. 2026-12-13; catching up 3 missed day(s)
- Error: europepmc: ReadTimeout

### PubMed/MEDLINE

- Status: **OK**; evidence type: `published_study`
- Window: 2026-12-11 .. 2026-12-13
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/11..2026/12/11]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/12..2026/12/12]`
- Query (this provider's own syntax): `("ulcerative colitis"[tiab] OR "colitis, ulcerative"[MeSH Terms])  [edat 2026/12/13..2026/12/13]`
- Canary (wide window, same syntax): 4581
- Duplicates: 0 cross-provider/in-provider, 17 already seen in earlier runs
- Rejected: not_relevant x10, out_of_scope x1

### ClinicalTrials.gov

- Status: **OK**; evidence type: `ongoing_trial`
- Window: 2026-12-11 .. 2026-12-13
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-11,2026-12-11]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-12,2026-12-12]`
- Query (this provider's own syntax): `cond=ulcerative colitis; AREA[LastUpdatePostDate]RANGE[2026-12-13,2026-12-13]`
- Canary (wide window, same syntax): 552
- Duplicates: 0 cross-provider/in-provider, 2 already seen in earlier runs

## Accepted this run (staging only)

- `SRC-507` [published_study] Anti-Neutrophil Cytoplasmic Antibody Positivity as a Marker of Disease Severity and Treatment Burden in Ulcerative Colitis: A Retrospective Cohort Study
- `SRC-508` [published_study] Real World Treatment Patterns and Determinants of Monthly Maintenance Costs of Adalimumab Therapy in Patients with Inflammatory Bowel Disease
- `SRC-509` [published_study] Decision-Tree-Based Machine Learning Models to Predict 30-Day Readmissions in Older Patients Hospitalized with Inflammatory Bowel Disease
- `SRC-510` [published_study] Preventive Effects of Tea Oligosaccharides from Wuyi Rock Tea (Camellia sinensis cv. 'Fujian-Shuixian') on DSS-Induced Ulcerative Colitis in Mice: Associations with Gut Microbiota and Intestinal Barrier Integrity
- `SRC-511` [published_study] Camellia oleifera Honey Alleviates Ulcerative Colitis in Mice in Association with Gut Microbiota and SCFA Remodeling and Suppression of the MyD88/NF-κB Pathway
- `SRC-512` [published_study] Mahonia bealei Ameliorates Inflammatory Response in DSS-Induced Ulcerative Colitis Mice in Association with Attenuation of PI3K-Akt/JAK-STAT/NF-κB Signaling and Modulation of Gut Microbiota Composition and Microbial Metabolites
- `SRC-513` [published_study] Toward Microbiota-Based Therapy for Ulcerative Colitis: Live Bifidobacterium, Synbiotics and Postbiotics
- `SRC-514` [published_study] Ultrasound Activity Scores in Ulcerative Colitis: Comparison Between the International Bowel Ultrasound Segmental Activity Score (IBUS-SAS) and Milan Ultrasound Criteria (MUC)
- `SRC-515` [published_study] Effects of Polysaccharide-Rich Extracts from Auricularia auricula and Selenium-Enriched Auricularia auricula on Ulcerative Colitis Mice Induced by DSS
- `SRC-516` [published_study] Current and Future Immune Targets in Treating Inflammatory Bowel Disease
- `SRC-517` [published_study] Real-World Effectiveness and Safety of Budesonide Multimatrix in Active Ulcerative Colitis: Factors Associated with 8-Week Clinical Remission
