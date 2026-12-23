# KvK C13426 (March of the Legions) — AI Agent Handoff & Analysis Guide

This repository contains live ROKSTATS datasets (captured **2026-12-23**) and interactive HTML reports for **KvK #C13426 — March of the Legions** (starts **2026-12-25**, 4 camps, 18 kingdoms). It is structured so another analyst or AI agent can immediately verify our findings and run deeper player-level or camp-level analyses without re-scraping ROKSTATS.

---

## 1. Strategic Context & Decision Problem

- **Our Camp:** **Earth** (Legion XIII: Gemina)
- **Alliance Decision:** Earth is adjacent on the map to both **Fire** (North) and **Wind** (East) and is choosing between two 2v2 coalitions:
  - **Option A:** **Earth + Fire** vs. **Water + Wind**
  - **Option B:** **Earth + Wind** vs. **Fire + Water**
- **Ultimate Reward (Star) Rule:** Only **one** of the two winning camps gets the ultimate reward, decided strictly by **who scores more DKP against enemies** between the two winning allies.
- **Exact DKP Formula:**
  $$\text{DKP} = (\text{T4 Kills} \times 4) + (\text{T5 Kills} \times 10) + (\text{Dead} \times 15)$$
- **Vacation Tickets Rule:** Accounts currently on vacation **cannot participate in C13426**, so all active projections strictly use **Effective (Excl. Vacation)** stats.

### Camp & Kingdom Roster (18 Kingdoms)

| Camp (Short Name) | Official Legion / Region | Kingdoms |
| :--- | :--- | :--- |
| **Fire** | Legion X: Equestris (Etruria) | `1076`, `1533`, `3653`, `3736`, `3855` (5 KDs) |
| **Earth** *(Us)* | Legion XIII: Gemina (Sabina) | `1185`, `2927`, `3019`, `3808` (4 KDs) |
| **Water** | Legion V: Alaudae (Rutuli) | `2298`, `3609`, `3640`, `3667` (4 KDs) |
| **Wind** | Legion VIII: Augusta (Volsci) | `1082`, `3224`, `3238`, `3571`, `3778` (5 KDs) |

---

## 2. Repository Contents & Data Dictionary

### `data/` — Source CSV Files (Scraped from `app.rokstats.online` on Dec 23, 2026)

1. **`data/kvk_c13426_kingdoms_ch25.csv`** *(18 rows)*
   - **Source:** `/api/kingdoms/seed-ranking?type=ch25&soc=true`
   - **Contains:** Current CH25-only kingdom metrics (`Power`, `Effective Power`, `Troop/Building/Tech/Commander Power`, `KP`, `Effective KP`, `T4 Kills`, `T5 Kills`, `Deaths`, `Effective Deaths`, `CH25`, `Acclaim (Max)`, `Effective Acclaim (Max)`, `Vacation Count`, `Vacation Power`, `Vacation KP`, `Vacation Deaths`, `Vacation Max Acclaim`, `Last KvK` summary, `GT Rank`, `GT Power`).
   - **Note:** `Camp` column uses official Legion names (`Legion X: Equestris`, etc.); map to Fire/Earth/Water/Wind using the table above.

2. **`data/kvk_c13426_kingdoms_t300.csv`** *(18 rows)*
   - **Source:** `/api/kingdoms/seed-ranking?type=t300&soc=true`
   - **Contains:** Same schema as `ch25`, using the Top 300 players view (default tab on ROKSTATS Seed Ranking).

3. **`data/kvk_c13426_last3_kvks.csv`** *(54 rows — 18 kingdoms × 3 KvKs)*
   - **Source:** `/api/kingdoms/seed-ranking/kvk-performance`
   - **Contains:** Aggregated per-KvK stats for each kingdom's last 3 completed KvKs (`KvK Index`: `1` = most recent, `2`, `3`), strictly verified in chronological order by `Close Date` (`#1`: Oct–Nov 2026, `#2`: Jun–Aug 2026, `#3`: Mar–Jun 2026). Includes `KvK Code`, `Story/Map`, `Season`, `Open Date`, `Close Date`, `KP`, `T4/T5 KP`, `T4 Kills`, `T5 Kills`, `Deaths`, `Acclaim`, `Healed`, `Power Start`, `Power End`, `Power Diff`, `CH25`, `Tracked Players`.

4. **`data/kvk_c13426_last_kvk_players.csv`** *(4,647 rows)*
   - **Source:** `/api/kvk/lost-kingdoms/<lkCode>/dashboard?grouping=day&refresh=false` across the 14 unique KvK #1 dashboards (`domain = Kingdom - 1000`).
   - **Contains:** Full tracked player roster at the end of each kingdom's **most recent KvK (#1)** with `Camp` (`Fire`/`Earth`/`Water`/`Wind`), `Kingdom`, `LastKvK`, `PlayerId`, `Name`, `Guild`, `CH`, end-of-KvK cumulative totals (`Power`, `KillPoints`, `Dead`, `T4`, `T5`, `Acclaim`, `TroopsHealed`), and during-KvK gains (`PowerDiff`, `KillPointsDiff`, `DeadDiff`, `T4Diff`, `T5Diff`, `AcclaimDiff`, `TroopsHealedDiff`, `TotalPoints`).

5. **`data/kvk_c13426_kvk2_players.csv`** *(4,813 rows)*
   - **Source:** Same ROKSTATS dashboard API across the 17 unique **KvK #2** dashboards. Same schema (`KvKCode` column instead of `LastKvK`).

6. **`data/kvk_c13426_kvk3_players.csv`** *(6,483 rows)*
   - **Source:** Same ROKSTATS dashboard API across the 17 unique **KvK #3** dashboards (including `#3855`'s Season 3 `#S31260` — note `3855` has 1,039 rows including non-CH25; always filter `CH >= 25` for apples-to-apples CH25 comparisons).

7. **`data/kvk_c13426_last_kvk_vs_now_ch25.csv`** *(18 rows)*
   - **Derived from:** `kvk_c13426_last_kvk_players.csv` (`CH >= 25`) vs. `kvk_c13426_kingdoms_ch25.csv`.
   - **Contains:** Exact End-of-Last-KvK CH25 totals vs. Dec 23 Total & Effective (Excl. Vacation) Power, KP, and Deaths, plus exact deltas and `%` shifts.

### `reports/` — Standalone Interactive HTML Dashboards

- **`reports/kvk_c13426_dashboard.html`**: ROKSTATS-style expandable Camps Ranking (`Last 3 KvKs Total`, `Last KvK (#1)`, `Current Stats & Vacation`), `Show Kingdoms` / `Ungroup` switches, clickable kingdom 3-KvK drawers, stacked camp bars, 3-KvK momentum chart, and Power vs. 3-KvK KP scatter plot.
- **`reports/kvk_c13426_alliance_report.html`**: Executive decision report comparing **Option A (Ally Fire)** vs. **Option B (Ally Wind)** with live view toggle (`True Adj. 3-KvK Avg`, `Adj. Last KvK (#1)`, `Raw 3-KvK Avg`) using exact `DKP = T4×4 + T5×10 + Dead×15` and Core Loyalty & Turnover table.

---

## 3. Methodology & Summary of Completed Analysis

### Per-KvK Roster Normalization (Zero Arbitrary Coefficients)
For each kingdom and each KvK $i \in \{1, 2, 3\}$ independently (filtering `CH >= 25`):
- Computed exact End-of-KvK-$i$ cumulative CH25 totals (`End_KP_i`, `End_Dead_i`).
- Normalized KvK $i$'s fighting output to **Dec 23 active CH25 rosters (excluding vacation)**:
  $$\text{Adj\_T4}_i = \text{T4Diff}_i \times \frac{\text{Now\_Eff\_KP}}{\text{End\_KP}_i}, \quad \text{Adj\_T5}_i = \text{T5Diff}_i \times \frac{\text{Now\_Eff\_KP}}{\text{End\_KP}_i}, \quad \text{Adj\_Dead}_i = \text{DeadDiff}_i \times \frac{\text{Now\_Eff\_Dead}}{\text{End\_Dead}_i}$$
  $$\text{Adj\_DKP}_i = (\text{Adj\_T4}_i \times 4) + (\text{Adj\_T5}_i \times 10) + (\text{Adj\_Dead}_i \times 15)$$
- Averaged across $i = 1, 2, 3$ for **True Per-KvK Adjusted 3-KvK DKP**.

### Key Verified Findings

| Camp | Eff. CH25 Power | Active KP Shift (K1→Now) | Adj. Last KvK DKP | True Adj. 3-KvK DKP | Raw 3-KvK Avg DKP | K1 DKP from Returning Core |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Earth** *(Us)* | 34.67B | -11.6% | 49.95B | 52.35B | 52.03B | **93.3%** |
| **Fire** | 48.07B | -15.1% | 50.01B | 55.33B | 51.02B | 79.6% |
| **Water** | 35.81B | -5.4% | 43.75B | 53.19B | 49.05B | 80.1% |
| **Wind** | 49.78B | -15.2% | 42.01B | 46.99B | 49.67B | 78.8% |

- **Option A (Ally Fire: Earth + Fire vs. Water + Wind):**
  - **2v2 War:** Easier war — **`+16.9%` KP / `+13.3%` Deaths** (Adj. Last KvK) and **`+9.0%` KP / `+9.5%` Deaths** (True Adj. 3-KvK Avg).
  - **Star Race (Earth vs. Fire):** Virtually dead even on Adj. Last KvK (**49.95B vs 50.01B, `-0.1%`**), `-5.4%` on True Adj. 3-KvK Avg (partly inflated by `#3855`'s Season 3 KvK #3 scaling), and `+1.1%` on Raw 3-KvK Avg. Earth's **93.3% loyal core** is a major qualitative edge.
- **Option B (Ally Wind: Earth + Wind vs. Fire + Water):**
  - **2v2 War:** Harder war — **`-2.9%` KP / `+1.1%` Deaths** (Adj. Last KvK) and **`-11.2%` KP / `+8.2%` Deaths** (True Adj. 3-KvK Avg) against Fire + Water (#1 and #2 on True 3-KvK DKP).
  - **Star Race (Earth vs. Wind):** Clear Earth favorite (**`+18.9%`** Adj. Last KvK, **`+11.4%`** True Adj. 3-KvK Avg).

### Important Data Caveats
- **Always filter `CH >= 25`** when aggregating the player CSVs (`kvk3_players.csv` includes non-CH25 rows for `#3855`'s Season 3 `#S31260`).
- **Season 3 scaling caveat:** `#3855` (Fire) and `#3808` (Earth) were much younger in KvK #3 (March–May 2026), so `Now_Eff_KP / End_KP_3` scales up their KvK #3 output significantly. Comparing **Adj. Last KvK (#1)** alongside **True Adj. 3-KvK Avg** and **2-KvK Avg (K1 + K2 only)** is recommended.
- **Notable kingdom-level quirks:**
  - `#2927` (Earth) has **9 vacation accounts carrying 63.0B KP (20% of its total KP)** — huge active impact.
  - `#1533` (Fire) has **13 vacation accounts (37.8B KP)** and lost `-60.4B` total KP after KvK #1.
  - `#1185` (Earth) lost `-87.4B` total KP (`-26.0%` active KP) after KvK #1.
  - `#3609` (Water) dropped `-117 CH25 (-46.6%)` yet lost only `-0.9%` KP — pure deadweight purge.
  - `#1082` (Wind) is `16.0B` power but extremely passive (`5.7B` 3-KvK avg KP).

---

## 4. Suggested Next Analyses for an AI Agent Picking Up This Work

1. **Whale / Top-Fighter Concentration Analysis:** Using `data/kvk_c13426_*_players.csv`, compare each camp's top 20 / top 50 / top 100 fighters by DKP, T5 kills, and deaths (e.g., how many `>500M DKP` or `>1B KP` players each camp has, and how top-heavy vs. deep each camp is).
2. **2-KvK Adjusted Average (Excluding Season-3 KvK #3):** Re-run the per-KvK adjusted DKP using only KvK #1 + KvK #2 to remove the `#3855` Season-3 scaling distortion.
3. **Player-Level Migration Quality Audit (`K3 → K2 → K1`):** Inspect the exact `PlayerId`s that left and joined each kingdom between KvKs—calculate average KvK DKP of departed players vs. staying core vs. new joiners to identify mercenary-dependent kingdoms.
4. **Live C13426 Roster Diff (Once KvK Starts Dec 25):** Once C13426's player list is live on ROKSTATS (`/api/kvk/lost-kingdoms/13426/dashboard`), diff its `PlayerId`s against `data/kvk_c13426_last_kvk_players.csv` to identify the **exact individual players who left or joined** every kingdom right before C13426.
5. **Kingdom Consistency & Variance:** Measure each kingdom's KvK-to-KvK DKP volatility (e.g., `#3667` swung from 30.9B KP in K2 to 7.7B in K1; `#3571` swung from 8.7B in K3 to 35.2B in K1) to model best-case / worst-case war scenarios.
