# Ethiopia Regional Malaria Surveillance CSVs (2024–2026)

Curated, tidy, UTF-8 CSV datasets aggregating publicly accessible subnational malaria surveillance data for Ethiopia's **12 regional states and 2 chartered city administrations** (post-2023 administrative boundaries), compiled as the empirical companion to [`malaria-data-sources-ethiopia-regions.md`](../malaria-data-sources-ethiopia-regions.md).

> **Zero-fabrication policy:** Every numerical entry traces directly to an official published table, an embedded EPHI Power BI surveillance graphic, a verified PDF vector line curve, or an explicit deterministic transformation (exact YTD differencing, published national total × published regional share, or ISO-week day-weighted pro-rating). Missing observations are left blank rather than synthetically interpolated, and every row carries explicit `value_type` (or `cases_source_type`), `source`, `source_url`, and `notes` provenance columns.

---

## 1. File Inventory

| File | Rows | Temporal Resolution & Coverage | Spatial Coverage | Primary Sources |
|---|---:|---|---|---|
| [`ethiopia_oromia_malaria_weekly_2024_2026.csv`](ethiopia_oromia_malaria_weekly_2024_2026.csv) | 108 | **Weekly (unbroken):** `2023-W52` and `2024-W01`–`2026-W03` (Jan 2024–Jan 2026) | Oromia (~42–44% of national burden) | Oromia Health Bureau / ODMC Weekly PHEM Bulletins (45 PDFs: Table 2 + Figure 6/7 vector curves) |
| [`ethiopia_oromia_malaria_monthly_2024_2026.csv`](ethiopia_oromia_malaria_monthly_2024_2026.csv) | 25 | **Monthly (unbroken):** `2024-01`–`2025-12` (24 complete months) + partial `2026-01` (18 days) | Oromia | ISO-week day-weighted aggregation of the Oromia weekly CSV |
| [`ethiopia_regions_malaria_weekly_2024_2025.csv`](ethiopia_regions_malaria_weekly_2024_2025.csv) | 121 | **Weekly snapshots:** 16 Epi-weeks across 2024–2025 (5 complete all-14-region weeks + 11 national/top-region weeks) | All 14 regional units + National | EPHI PHEM Power BI dashboards & weekly bulletins via EDRMC (2024–2025) & WHO AFRO OEW |
| [`ethiopia_regions_malaria_ytd_and_intervals_2024_2025.csv`](ethiopia_regions_malaria_ytd_and_intervals_2024_2025.csv) | 253 | **Multi-week / bimonthly / YTD:** 7 exact non-overlapping all-14-region intervals (`2024 W01–W33`, `2025 W01–W19`), Jul–Aug & Sep–Oct 2025 bimonthly top-5, and 2024–2025 YTD/annual totals | All 14 regional units + National | EPHI PHEM dashboards (via EDRMC), UNICEF Ethiopia SitReps (2024–2025), Health Cluster (May 2024), WHO `2024-DON542`, WHO AFRO OEW, WHO Ethiopia IRIS |
| [`ethiopia_regions_malaria_annual_2018efy_moh.csv`](ethiopia_regions_malaria_annual_2018efy_moh.csv) | 15 | **Annual benchmark (2018 EFY):** 8 Jul 2025 – 7 Jul 2026 (plus ESS population denominators 2015–2019 EFY) | All 14 regional units + National | MoH Ethiopia *Health and Health-Related Indicators 2018 EFY* (Tables 3, 26 & 27) |
| [`ethiopia_regions_malaria_annual_context_2014_2024.csv`](ethiopia_regions_malaria_annual_context_2014_2024.csv) | 22 | **Annual surveillance context:** 2014–2024 (11 years each) | Amhara (166 districts) & Tigray (RHB PHEM) | Peer-reviewed Regional Health Bureau PHEM analyses (`PMC12001573`, `PMC12645681`) |

---

## 2. Provenance & `value_type` Definitions

Always filter on `value_type` (or `cases_source_type`) before modelling so exact counts and derived quantities are handled appropriately:

| Tag | Meaning |
|---|---|
| `exact_table` / `exact_table_curr` / `exact_table_prev` | Exact integer published in an official report table (ODMC Table 2 current/previous-week column, MoH HHRI Tables 3/26/27, or RHB peer-reviewed table). |
| `exact_dashboard` | Exact integer read from an official EPHI PHEM Power BI regional bar chart embedded in EDRMC bulletins; verified at high DPI so all 14 regional counts sum with `diff = 0` to the printed national total. |
| `exact_text_report` | Exact integer reported in official narrative text (EDRMC, Health Cluster, UNICEF, WHO AFRO / WHO Ethiopia). |
| `exact_ytd_diff` | Exact non-overlapping regional count obtained by subtracting consecutive `exact_dashboard` all-14-region YTD checkpoints (`YTD_t − YTD_{t-1}`). |
| `vector_chart_digitised` | Weekly count extracted directly from floating-point vector coordinates of ODMC Figure 6 PDF line paths (used only on intermediate Oromia weeks not covered by a published Table 2). |
| `pro_rated_from_weekly` | Calendar-month sum computed by allocating each ISO week's cases proportionally to the number of week days (`d / 7`) falling inside the month. |
| `derived_from_published_share` | Regional estimate computed as `round(national_cases_ref × regional_share_pct / 100)` where an official bulletin printed the exact national total and regional percentage shares without raw regional integers. |
| `lower_bound_text_report` / `derived_from_lower_bound_share` | Used only for WHO `2024-DON542`, which states `"over 7.3 million"` cases (`7,300,000` lower bound) alongside exact regional death counts. |
| `share_only` | Published regional percentage share for weeks where the bulletin omitted the national weekly count (`cases` intentionally left blank). |

---

## 3. Verification & Cross-Validation Summary

1. **EPHI Power BI all-14-region snapshots (`diff = 0` exact sums):** All 12 regional bar series (7 cumulative YTD snapshots: `2024-W04`, `W12`, `W29`, `W33`, `2025-W06`, `W11`, `W19`; and 5 single-week snapshots: `2024-W04`, `W33`, `2025-W06`, `W11`, `W19`) were verified programmatically to sum to the exact printed EPHI national total (`diff = 0` to the single case on all 12 series). All 7 consecutive YTD differences are strictly non-negative for every region and telescope back to the terminal YTD totals identically.
2. **Oromia ODMC vector extraction accuracy:** Across **54 exact ODMC Table 2 weeks** spanning 2024, 2025, and 2026 (`2024`: 33 weeks; `2025`: 18 weeks; `2026`: 3 weeks), vector-extracted Figure 6 counts match exact Table 2 counts with **maximum error `0.258%` and median error `0.061%`** (median difference 24–45 cases out of 20,000–166,000). Across the 18 overlapping weeks of 2025 (`W01–W18`), weekly Slide Positivity Rates (`spr_pct`) extracted independently from ODMC `2025-W18` (Figure 7) and `2026-W03` (Figure 7) agree within **`≤ 0.04` percentage points**.
3. **Cross-source Oromia reconciliation:**
   - Single-week exact ODMC counts match EPHI Power BI single-week Oromia counts **to the exact integer** on `2024-W04` (`37,492`), `2024-W33` (`129,824`), `2025-W06` (`53,997`), and `2025-W11` (`36,437`).
   - ODMC exact counts confirm EDRMC/EPHI narrative shares on `2024-W15` (`28,199` vs `82,038 × 34.37% = 28,196`), `2024-W37` (`96,802` vs `195,597 × 49.5% = 96,821`), `2024-W50` (`114,450 / 269,853 = 42.41%` vs printed `42.4%`), and `2025-W15` (`34,557` vs `115,716 × 29.9% = 34,599`).
   - Over July–October 2025 (4 months), the day-weighted Oromia vector sum (`841,830`) matches UNICEF SitReps No. 4 + No. 5 implied Oromia burden (`847,286`) within **`0.64%`**.
4. **MoH 2018 EFY (`2018_HHRI.pdf`) exact sums:** All 8 core columns in Table 26 (`total_population`, `population_at_risk`, confirmed cases `<5`, `≥5`, `total`, and deaths `<5`, `≥5`, `total`) sum across the 14 regional units to the printed National total with **`diff = 0`**. (An upstream discrepancy in MoH Table 27 — where the printed National IRS `population_protected` of `6,891,483` exceeds the sum of the 11 listed regions `6,385,392` by `506,091`, while planned and sprayed structures sum identically — is preserved verbatim and documented in `notes`.)

---

## 4. Harmonised Administrative Names & Calendars

- **Standardised 14 regional units (2023+ boundaries):** `Addis Ababa`, `Afar`, `Amhara`, `Benishangul-Gumuz`, `Central Ethiopia`, `Dire Dawa`, `Gambella`, `Harari`, `Oromia`, `Sidama`, `Somali`, `South Ethiopia`, `South West Ethiopia Peoples'`, `Tigray` (plus `National`).
- **Epi-week convention:** EPHI, ODMC, and WHO AFRO use **ISO 8601 Monday–Sunday epidemiological weeks** (verified against WHO AFRO dates such as `2025-W15 = 7–13 Apr 2025` and `2025-W31 = 28 Jul–3 Aug 2025`). Note that `2025-W01` starts on Monday `2024-12-30` (so `2025 W01–W06` spans 42 days even though EPHI dashboard headers informally read `"since Jan 1, 2025"`).
- **Ethiopian Fiscal Year (EFY):** `2018 EFY` spans **Hamle 1, 2017 EC to Sene 30, 2018 EC** (`2025-07-08` to `2026-07-07` Gregorian).
- **Case definitions:** EPHI PHEM / ODMC 2024–2025 totals combine laboratory-confirmed (~91–96%) and clinical cases (`confirmed_and_clinical`); ODMC `2026-W01`–`W03` Page 1 highlights state `Confirmed` only (`confirmed_only`); MoH `2018_HHRI.pdf` Table 26 reports confirmed HMIS cases only (`6,758,309`, vs `6,894,153` confirmed + clinical nationally in `APR_2018.pdf`).

---

## 5. Intentional Exclusions & How to Obtain a Full 14 × 24 Monthly Panel

Several public files were inspected and **deliberately excluded** to preserve data integrity:

- **EDRMC Monthly Bulletins for June–November 2025:** Starting in June 2025, EDRMC stopped reproducing EPHI national PHEM malaria summaries and switched to partial regional disaster-office outbreak tables (listing only 11,000–40,000 cases/month across 4–5 regions, compared with true EPHI PHEM volumes >600,000/month). Mixing those partial counts with EPHI PHEM data would introduce an order-of-magnitude discontinuity.
- **HDX `Ethiopia-malaria-incidence-rate-1990-2019.xlsx` (EPHI/GBD):** Covers pre-split 11 regions only (ending 2019, modelled GBD rates rather than surveillance counts) and contains identical duplicated columns in the upstream workbook (`Benishangul == Oromiya` and `Gambela == SNNP` in every year).
- **Restricted portals:** APHI-RDMC (`rdmc.aphi.gov.et`, HTTP 401 request-a-copy) and EPHI NDMC / MoH DHIS2 (`ndmc.ephi.gov.et` / `dhis.moh.gov.et`) require formal institutional authorisation. Obtaining an unbroken 14-region × 24-month (or 104-week) observed panel outside Oromia requires a formal data request to EPHI NDMC (`data.ndmc@ephi.gov.et`) or Regional Health Bureaus as detailed in [`malaria-data-sources-ethiopia-regions.md`](../malaria-data-sources-ethiopia-regions.md).
