# UC Evidence-Discovery — Daily Run Report

**Run ID:** `uc-exp-4bf5096f5c30` · **Run:** https://github.com/janakiramvit/uc-agent/actions/runs/51159280927 · **Date:** 2026-12-22
**Run status:** `completed`

> Automated discovery + staging only. Nothing here is clinically approved. All new records are
> `pending_clinical_review`. No application code, deployment, Vercel config, Supabase table, or
> production RAG/vector index was touched. No paid model or API call was made.

## Limits vs actuals

| Limit | Ceiling | This run |
|---|---|---|
| Internal research | 450s soft / 540s finalize | 53.7s |
| Discovery queries | 40 | 15 |
| Records screened | 200 | 196 |
| New sources accepted | 40 | 16 |
| Candidate excerpts | 100 | 19 |
| PDFs archived | 0 (policy) | 0 |

## Dispositions

| Disposition | Count |
|---|---|
| accepted | 16 |
| deferred | 29 |
| duplicate | 122 |
| rejected | 29 |

## QA

16 / 19 automated checks PASS
(automated QA is **not** clinical approval).

## Exact next operation

```json
{
  "description": "Next run: search every configured provider (Europe PMC, PubMed, ClinicalTrials.gov, AGA, ACG, ECCO, NICE, BSG) for evidence published or updated since that provider's last successful cutoff (state/provider-state.json). Skip every identifier in processedSourceIdentifiers. Allocate new ids from SRC-616/CLM-635 onward.",
  "topicId": "T-UCX-03",
  "searchId": null,
  "cursor": 0,
  "firstNewSourceId": "SRC-616",
  "firstNewClaimId": "CLM-635",
  "doNot": [
    "approve any source or claim",
    "download a PDF whose redistribution licence is not established",
    "promote anything to the production RAG/vector index or Supabase",
    "convert Crohn's-only or IBD-general findings to UC-specific claims",
    "make any paid model or API call"
  ]
}
```
