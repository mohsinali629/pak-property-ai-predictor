# PropertyAI — Project Development Log

Chronological engineering record for the PropertyAI platform (PSEB AI Bootcamp Project).

---

## Milestone 1 — Stage 1: Dataset Audit & Initial Engineering Strategy
- **Date:** 2026-11-27
- **Task:** Independently audit `property_dataset_lahore_karachi.csv`, verify schema and data quality, assess suitability, and define initial preprocessing and ML architecture strategy.
- **Work Completed:**
  - Created `src/data_audit.py` to perform reproducible verification of dimensions, column types, missingness, duplicates, category-purpose consistency, price parsing, area unit conversions, location hierarchy collisions, and segment correlations.
  - Organized raw dataset copy under `data/property_dataset_lahore_karachi.csv` per project structure.
  - Generated `reports/data_quality_report.md` documenting all verified statistics and engineering recommendations.
- **Important Decisions:**
  - Standardize internal continuous area representation on `size_sqft` (since `size_sqft / size_marla == 272.25` across all 5,643 records, and Karachi `Sq. Yd. * 9` is exact in sq.ft while `size_marla` has 2-decimal rounding).
  - Scope platform strictly to **Houses** in **Lahore** and **Karachi**; treat the 41 missing `property_type` rows as `'Unknown'` rather than forcing `'House'`.
  - Condition all location features on `city` to prevent cross-city DHA Phase 1–8 collisions.
  - Exclude `listing_id`, `price`, `size`, `source_url`, `source_site`, `added`, and `scraped_at` from predictive features.
  - Use group-aware or deduplicated splitting in Stage 2+ to prevent leakage across 103 extra near-duplicate listings and 1 duplicate `source_url`.
- **Actual Results:**
  - Verified 5,643 rows × 20 columns: Lahore Buy (2,061), Lahore Rent (1,006), Karachi Buy (1,538), Karachi Rent (1,038).
  - Verified missing values: `neighbourhood` (73), `beds` (127), `baths` (170), `property_type` (41).
  - Verified `price_pkr` has 0 missing/invalid rows and matches `price` text 100%; `size_sqft` matches parsed `size` text using `272.25 sq.ft/marla` within `0.05 sq.ft`.
  - Observed strong log-linear correlation between `size_sqft` and `price_pkr` (`r = 0.765` to `0.901` across segments).
- **Issues Identified:**
  - 7 exact `location` strings overlap between Lahore and Karachi.
  - 473 of 988 locations appear only once; 1 casing variant (`Wapda Town` vs `WAPDA Town`).
  - 103 extra near-duplicate listings with distinct `listing_id`s pose train-test leakage risk.
  - Rental segment contains occasional commercial/industrial/portion listings inside House listings.
- **Next Steps:**
  - Proceed to **Stage 2 — EDA and Preprocessing**: inspect missing libraries (`matplotlib`, `seaborn`, `fastapi`, `xgboost`, `catboost` in `.venv` or environment), implement `src/preprocessing.py` and EDA script, produce the 15 required visualizations in `reports/figures/`, and write the EDA & outlier analysis summary.
