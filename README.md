# NYC Yellow Taxi Trip Data Analysis

A large-scale data engineering and machine learning pipeline built on **Apache PySpark** to analyze NYC TLC Yellow Taxi trip data from January 2023 through December 2025 (~128 million records).

---

## Overview

This project covers the full data lifecycle — from raw ingestion to machine learning — across four main stages:

1. **Dataset Loading** — Parallel download of monthly `.parquet` files from the NYC TLC public dataset, followed by schema harmonization across three years of data into a unified staging layer.
2. **Data Cleaning & Querying** — Removal of invalid rows based on business rules (trip duration, fare ranges, TLC surcharge constraints), null imputation, outlier capping, column renaming, and feature derivation.
3. **Feature Engineering** — Construction of analytical features including rush-hour flags, airport trip detection, distance bucketing, borough indexing, log-transformed targets, and tip percentage calculation.
4. **ML Models** — Three Spark MLlib models targeting different analytical goals.

---

## Machine Learning Models

| # | Task | Algorithm | Key Result |
|---|------|-----------|------------|
| 1 | Trip Duration Prediction | GBT Regressor | R² = 0.70, MAE = 3.85 min |
| 2 | Tip % Prediction | Random Forest Regressor | R² = 0.21, MAE = 7.33% |
| 3 | Hot Zone Detection | KMeans Clustering (k=8) | Silhouette = 0.55 |

---

## Key Findings

- **Trip duration** is strongly predictable from distance and time-of-day signals (R² ≈ 0.70). Trip distance alone accounts for ~71% of GBT feature importance.
- **Tipping behavior** is data-limited — fare amount and distance provide ~68% of Random Forest importance, but core drivers (rider demographics, service quality) are absent from TLC records, capping R² near 0.21.
- **Hot zones** are concentrated in a small geographic area: all top 8 pickup zones fall within Manhattan (Midtown, Upper East Side, Times Square), accounting for 219K–343K average hourly trips.
- Cluster analysis reveals a sharp tipping disparity: Manhattan zones show 20–26% average tip rates while outer borough zones drop to 2–4%.

---

## Big Data Optimizations

- **Broadcast Hash Join** — The 265-row zone lookup table is broadcast to all executors, avoiding a Sort-Merge Shuffle on the 128M-row trip dataset.
- **DISK_ONLY Persistence** — The enriched DataFrame is cached to disk so the feature engineering DAG executes only once for both supervised models and demand aggregation.
- **Dynamic Partition Overwrite** — Staging writes use `partitionOverwriteMode=dynamic` to replace only the relevant year/month partitions.
- **Adaptive Query Execution** — Runtime partition coalescing and skew join handling enabled via `spark.sql.adaptive.enabled=true`.
- **Parquet + Predicate Pushdown** — Columnar storage with year/month partitioning allows Spark to prune irrelevant partitions at read time.

---

## Tech Stack

- **Engine:** Apache PySpark (Google Colab A100)
- **Storage format:** Parquet (partitioned by year/month)
- **ML library:** Spark MLlib
- **Visualization:** Matplotlib, Folium (interactive hot zone map)
- **Data source:** [NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

---

## Dataset

- **Source:** NYC Taxi & Limousine Commission (TLC) Yellow Taxi Trip Records
- **Period:** January 2023 – December 2025
- **Volume:** ~128 million trip records across 36 monthly `.parquet` files
- **Schema:** 20 canonical columns including fare components, location IDs, timestamps, and surcharges

---

## Project Structure
