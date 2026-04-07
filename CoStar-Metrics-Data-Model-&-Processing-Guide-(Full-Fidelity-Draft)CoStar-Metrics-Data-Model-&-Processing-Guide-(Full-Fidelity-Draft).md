# CoStar Metrics Data Model & Processing Guide (Full Fidelity Draft)

> This version preserves the original level of detail and intent from the source while improving structure, readability, and implementation clarity. No material logic has been removed—only organized and annotated.

---

## 1. Core Field Definitions

### 1.1 Property & External Lookup Fields

These fields are not derived within the pipeline and must be sourced via lookup tables or metadata joins (primarily `metrics_fact_costar`).

| Field | Definition |
|------|------------|
| property_code | External Lookup – Preferred unique identifier (6-character code when available) |
| property_name | External Lookup |
| property_shortname | External Lookup |
| census_id | External Lookup |
| cs_id | External Lookup – Competitive Set Identifier |
| cs_no | Set01 \| Set02 \| Set03 |
| cs_reference | External Lookup |
| brand | External Lookup |

> **Note:** These fields must be resolved prior to metric calculations to ensure downstream joins (especially comp set comparisons) are accurate.

---

### 1.2 Calendar & Time Dimension Fields

| Field | Definition / Format |
|------|---------------------|
| month | Month, Proper Case (e.g., January, February, March…) |
| month_name | Prior Year Month, Proper Case |
| cy | Numeric 4-digit Current Year (e.g., 2026) |
| py | Numeric 4-digit Prior Year (e.g., 2025) |
| weekday | Weekday, Proper Case Current Year (e.g., Monday) |
| weekday_py | Weekday, Proper Case Prior Year |
| week_no | Numeric Week Number (custom logic below) |
| week_no_py | Prior Year Week Number |
| dow | Day of Week Abbreviation (SUN–SAT) |
| day | Day with leading zero (01–31) |
| stay_date | Calendar Date (YYYY-MM-DD, Current Year) |
| stay_date_py | Calendar Date (YYYY-MM-DD, Prior Year) |
| no_days | Number of days represented in aggregation |
| no_days_py | Prior Year equivalent |

---

### 1.3 Capacity & Derived Operational Fields

| Field | Definition |
|------|------------|
| physical_capacity | External Lookup |
| cs_physical_capacity | External Lookup |

#### Room Nights Sold (RMS)

```
rms = ROUND(occ * (rooms_available / 100))
rms_py = ROUND(occ_py * (rooms_available_py / 100))
cs_rms = ROUND(cs_occ * (cs_rooms_available / 100))
cs_rms_py = ROUND(cs_occ_py * (cs_rooms_available_py / 100))
```

#### Revenue

```
rev = rms * adr
rev_py = rms_py * adr_py
cs_rev = cs_rms * cs_adr
cs_rev_py = cs_rms_py * cs_adr_py
```

> **Important:** RMS is derived—not provided. This is critical for reproducibility and should be consistent across all calculations.

---

## 2. Required Metric Framework

### 2.1 Primary Metrics

```
metrics = occ | adr | revpar
```

These are the canonical STR/CoStar metrics and must be present in all datasets.

---

### 2.2 Source Data Mapping (Excel Structure)

| Metric | Source Tab |
|--------|------------|
| occ | Occ |
| adr | ADR |
| revpar | RevPAR |

> Each tab represents the same dimensional structure and must be normalized into a unified dataset.

---

## 3. Competitive Set Handling

### 3.1 Identification

Competitive sets are defined by tab suffix:

```
_1 | _2 | _3
```

### 3.2 Processing Requirements

- Each competitive set must be processed independently
- Each set produces a distinct dataset/output
- Each must map to:

```
cs_no = Set01 | Set02 | Set03
```

### 3.3 Variability Consideration

- Reports may contain fewer or more sets
- Logic must be dynamic, not hardcoded to 2 or 3 sets

---

## 4. Metric Expansion & Calculation Logic

### 4.1 Base Expansion Pattern

```
{{metric}}
{{metric}}_py
cs_{{metric}}
cs_{{metric}}_py
industry_{{metric}}
industry_{{metric}}_py
```

---

### 4.2 Prior Year (PY) Calculation

```
PY = TY / (1 + pct_chg)
```

Applied to:
- property metrics
- comp set metrics
- industry metrics

> **Edge Case:** If `pct_chg` is null or zero, fallback logic must be applied to avoid divide-by-zero errors.

---

### 4.3 Percent Change Fields

```
{{metric}}_pct_chg
cs_{{metric}}_pct_chg
industry_{{metric}}_pct_chg
```

---

### 4.4 Index Calculations

```
{{metric}}_index
{{metric}}_index_py
cs_{{metric}}_index
cs_{{metric}}_index_py
industry_{{metric}}_index
industry_{{metric}}_index_py
```

> Index typically represents performance vs comp set or industry baseline.

---

### 4.5 Ranking Fields

```
{{metric}}_rank
{{metric}}_pct_chg_rank
```

---

## 5. Property Identification Logic (Critical)

### Processing Priority Order

#### 1. Primary Method (Preferred)
- Extract 6-character `property_code` from filename
- Example: `MSPHEH`

#### 2. Secondary Method
- Extract STR ID

#### 3. Tertiary Method
- Match using `property_name`

> This fallback structure ensures ingestion never fails due to missing identifiers.

---

### 5.1 Session Handling

Once identified:
- Store as global/session variable
- Use consistently across all tabs and transformations

---

## 6. Data Validation & Alignment

### 6.1 Fact Table Validation

All processed data must align with:

```
metrics_fact_costar
```

### 6.2 Required Checks

- `cs_id` must match expected comp set
- Property metadata must match
- Room counts must align

> These validations are REQUIRED before index or ranking calculations.

---

## 7. Competitive Set Change Scenarios

### Scenario 1: Set Reclassification

- Example: Set03 becomes Set01
- Impact: Benchmark comparison shifts
- Detection: Change in `cs_id`

---

### Scenario 2: Component Modification

- Comp set composition changes

**Required Action:**
- Insert new row in `metrics_fact_costar`
- Preserve historical comp set integrity

---

## 8. Metadata Enrichment Requirements

After matching property + comp set:

Populate:

- property_code
- property_name
- property_shortname
- brand
- cs_id
- cs_no
- cs_reference
- physical_capacity
- cs_physical_capacity
- rms / rms_py
- cs_rms / cs_rms_py
- rev

---

## 9. Competitive Set ID Definition (cs_id)

```
cs_id = STR IDs concatenated with hyphens
```

Example:

```
65206-54429-55653-44555-56751-39388
```

> This uniquely defines comp set composition and must be treated as immutable per configuration.

---

## 10. Week Number Logic (Custom)

- Week Start: Sunday
- Week 1: Contains January 1
- Increment: Each Sunday increases week number

> ⚠️ This is NOT ISO week logic (which starts Monday). Must be explicitly implemented.

---

## 11. Full metrics_fact_costar Table Reference

(Expanded for completeness)

| Field | Type | Description |
|------|------|-------------|
| index | INTEGER | Sequential identifier |
| property_code | STRING | Property identifier |
| census_id | INTEGER | Census identifier |
| cs_no | STRING | Comp set label |
| cs_reference | STRING | Comp set reference |
| chain_id | STRING | Hotel chain identifier |
| property_name | STRING | Property name |
| brand | STRING | Brand classification |
| city | STRING | City |
| state | STRING | State |
| country | STRING | Country |
| available_rms | INTEGER | Available rooms |
| open_date | INTEGER | Opening date |
| cs_type | STRING | Comp set type |
| cs_owner | STRING | Comp set owner |
| compliance_status | STRING | Compliance status |
| delete_on_date | INTEGER | Deletion marker |
| cs_status | STRING | Comp set status |
| cs_census_id | INTEGER | Comp set census ID |
| cs_property_name | STRING | Comp set property name |
| cs_brand | STRING | Comp set brand |
| cs_city | STRING | Comp set city |
| cs_state | STRING | Comp set state |
| cs_country | STRING | Comp set country |
| cs_rms | INTEGER | Comp set rooms |
| cs_open_date | INTEGER | Comp set open date |
| creation_date | INTEGER | Record creation date |
| legacy_position | INTEGER | Historical position |
| cs_available_rms | INTEGER | Comp set available rooms |

---

## 12. Implementation Notes (Preserved + Expanded)

### 12.1 Data Pipeline Flow

1. Ingest raw Excel
2. Normalize Occ / ADR / RevPAR tabs
3. Flatten structure (row-level)
4. Apply comp set segmentation
5. Compute derived metrics (RMS, Rev, PY)
6. Validate against fact table
7. Load into warehouse (BigQuery)

---

### 12.2 Recommended Base Metrics Storage

Store minimum reproducible inputs:

- rooms_available
- rooms_sold (or RMS derivation)
- room_revenue

Enables:
- Recalculation of OCC, ADR, RevPAR
- Index recomputation
- YoY reconstruction

---

### 12.3 Known Failure Points

- Missing property_code in filename
- STR ID parsing inconsistencies
- cs_id mismatch
- Null pct_chg breaking PY calculations
- Week number misalignment
- Duplicate rows across comp sets

---

### 12.4 Suggested Enhancements

- Processed file manifest (for resume/idempotency)
- File hash tracking
- Raw snapshot storage prior to transformation

---

## Source Reference

Original specification preserved from user input

fileciteturn0file0

