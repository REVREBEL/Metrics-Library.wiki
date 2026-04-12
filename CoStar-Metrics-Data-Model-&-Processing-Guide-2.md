# CoStar Metrics Data Model & Processing Guide

This document defines the required schema, processing logic, and data handling standards for ingesting and transforming CoStar (STR) performance reports into the `metrics_fact_costar` dataset.

---

## 1. Core Data Fields

### Property & Metadata Fields

| Field | Description |
|---|---|
| property_code | External lookup (preferred primary identifier) |
| property_name | External lookup |
| property_shortname | External lookup |
| census_id | External lookup |
| cs_id | External lookup (competitive set identifier) |
| cs_no | `Set01`, `Set02`, or `Set03` |
| cs_reference | External lookup |
| brand | External lookup |

---

## 12. Additional Implementation Notes (Added for Clarity)

### A. Recommended Naming Conventions

- Fact table: `metrics_fact_costar`
- Derived views: `vw_metrics_*`
- Snapshot tables: `snap_metrics_*`
- Dimensions: `dim_property`, `dim_comp_set`

---

### B. Minimum Required Base Metrics (Best Practice)

To ensure reproducibility of all calculations, always store:

- rooms_available
- rooms_sold (derived from RMS if needed)
- room_revenue

This allows recomputation of:

- Occupancy
- ADR
- RevPAR
- Index values
- YoY comparisons

---

### C. Data Pipeline Guidance

Recommended flow:

1. Ingest raw Excel
2. Normalize tabs (Occ / ADR / RevPAR)
3. Flatten into row-based structure
4. Apply comp set segmentation
5. Calculate PY + index metrics
6. Validate against fact table
7. Load into BigQuery

---

### D. Common Failure Points

- Missing property_code in filename
- Misaligned comp set (`cs_id` mismatch)
- Incorrect PY calculation when pct_chg is null
- Week number inconsistencies
- Duplicate rows across comp sets

---

### E. Suggested Enhancements

- Maintain a processed file manifest for idempotent ingestion
- Add checksum/hash for file tracking
- Store raw ingestion snapshot before transformation

---

## Source

Original specification provided by user

fileciteturn0file0