# HealthLynk-Sync — Provider & Practice Directory Update Pipeline

A fully working AI pipeline that keeps the HealthLynked provider and practice directory accurate and up to date.

## What it does

- Queries the **real NPPES NPI Registry API** (free, no API key needed)
- **Normalizes** addresses, phone numbers, specialties, and names
- **Compares** existing records against live government data
- **Scores** every change using `FCS = S × A × R` (Source agreement × Accuracy × Reliability)
- **Routes** records to: `AUTO_UPDATE` / `SECONDARY_VERIFY` / `HUMAN_REVIEW` / `NO_CHANGE`
- Writes an **immutable audit log** for every record processed

## Cost

**$0.00 per record** — NPPES API is completely free with no API key required.

## Quick start

```bash
pip install -r requirements.txt
python pipeline.py
```

## How it works

```
Provider record (NPI + existing fields)
        ↓
Stage 1 — Staleness triage (days since last verified)
        ↓
Stage 2 — NPPES API lookup (free government database)
        ↓
Stage 3 — Normalization (address → USPS, phone → E.164, specialty → NUCC)
        ↓
Stage 4 — Field comparison (Levenshtein + exact match)
        ↓
Stage 5 — Confidence scoring (FCS = S × A × R)
        ↓
Stage 6 — Decision routing (auto_update / secondary_verify / human_review / no_change)
        ↓
Stage 7 — Audit log (immutable JSONL record)
```

## Confidence formula

```
FCS(field) = S × A × R

S = Source agreement  : 1.00 all agree | 0.75 majority | 0.40 conflict | 0.70 single source
A = Accuracy similarity: Levenshtein ratio for strings, exact for phone/NPI, geo for address  
R = Source reliability : NPPES 1.00 | PECOS 0.97 | State Board 0.90 | Website 0.75

Overall confidence = weighted mean of all field FCS scores
  Address 0.30 | Phone 0.25 | Active status 0.20 | Specialty 0.15 | Practice name 0.10

Routing thresholds:
  ≥ 0.85 → AUTO_UPDATE
  0.65–0.84 → SECONDARY_VERIFY
  < 0.65 → HUMAN_REVIEW
```

## Sample output

```json
{
  "provider_id": "HL_001",
  "npi": "1992703548",
  "recommended_action": "auto_update",
  "overall_confidence": 0.91,
  "changes": [
    {
      "field": "address",
      "old_value": "100 Main St, Naples, FL 34102",
      "new_value": "250 Health Park Dr, Fort Myers, FL 33908",
      "field_confidence": 0.92,
      "supporting_sources": ["NPPES"]
    }
  ],
  "reason": "High confidence (0.91). All changes confirmed by NPPES registry.",
  "audit_log_id": "audit-a3f7c-20260514",
  "api_cost_usd": 0.0
}
```

## Data sources used

| Source | Type | Cost | Trust |
|--------|------|------|-------|
| NPPES NPI Registry | REST API | Free | 1.00 |
| PECOS / CMS | Bulk CSV | Free | 0.97 |
| State Medical Boards | Web scrape | Free | 0.90 |
| Practice website | HTTP probe | Free | 0.75 |
| LLM (Claude API) | API call | ~$0.003/call | Used sparingly |

## Output files

- `audit_log.jsonl` — immutable append-only audit trail
- `batch_results_*.json` — full results for each batch run

## Submission

HealthLynked Hackathon 2026 — Option C: Hybrid Submission  
Architecture proposal + working prototype
