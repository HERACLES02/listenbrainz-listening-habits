# ListenBrainz Listening Habits (2024–2026)

![Dashboard Overview](powerbi/dashboard-overview.png)

## Problem
Turn 14,600 raw UTC ListenBrainz plays into an accurate, interactive view of personal listening habits in local time (`Asia/Dhaka`, UTC+6).

## How I Solved It
1. **Data Quality Audit (Python / pandas)**
   - Checked missing values (`release_name`: 63, `recording_mbid`: 3,209; core columns: 0 nulls).
   - Audited empty/whitespace strings and exact duplicate rows (0 found).
   - Identified **989 timestamp-collision rows (6.8%)** across 439 timestamps—all different songs (clusters of 2–8 plays), largely from live/sync clients by rate. **Kept all rows** to avoid distorting play counts and flagged them with `has_ts_collision`.
   - Flagged casing variants (`1,260` exact vs. `1,232` case-insensitive unique artists; `2,372` vs. `2,327` tracks).
2. **Feature Engineering**
   - Converted `listened_at_utc` → timezone-aware `listened_at_dhaka` (`+06:00`).
   - Extracted `date`, `hour`, `day_of_week`, `day_num` (for Monday–Sunday sorting), and `year_month`.
   - Exported with `utf-8-sig` encoding to preserve Unicode/Japanese artist and track titles.
3. **Interactive Dashboard (Power BI)**
   - Built KPI cards, a linear monthly trend chart, hourly bar chart, Top 10 Artists & Tracks, a conditional-formatted Day × Hour heatmap, and a `submission_client` dropdown slicer.

## Key Findings
- **14,600 total plays** across **816 active listening days** (~17.9 plays/active day), **1,232 unique artists**, and **2,327 unique tracks** (case-insensitive).
- **Strong late-night habit:** Peak listening occurs from **9 PM–1 AM Dhaka time** (quietest between 4–6 AM), with a smaller mid-afternoon bump around **3–4 PM**.
- **Top artists:** **ERRA** (329 plays) and **Bad Omens** (299 plays).

## Tools Used
Python (`pandas`), Google Colab, Power BI Desktop