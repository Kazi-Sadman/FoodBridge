# FoodBridge – Data Science Extension (CSC 4162 Final-Term Project)

**Mid-term app:** FoodBridge records food donations, recipients and distributions so surplus food is not wasted or given twice.
**Final-term extension:** a data-science workflow on a real surplus-food recovery log (university dining halls, 2018–2019) to understand where, when and what kind of surplus appears, and to predict how large a pick-up will be.

## Problem and objectives
1. Clean and understand the real surplus-food records.
2. Find which dining halls, food groups, months and storage types produce the most surplus (EDA).
3. Predict the quantity of a pick-up (regression) and flag likely large pick-ups (classification) to help coordinators plan.

| FoodBridge concept | Dataset column |
|---|---|
| Donor | `dining_hall` |
| Food category / name | `food_group` / `food_item` |
| Quantity | `quantity` |
| Donation date | `date` |

## Dataset
- **Raw:** `data/raw/RFR_Data_2018-2019.csv` (1,133 rows × 14 columns). **Source: TODO – add organisation name / URL before submission.** Weight unit is not stated in the file (assumed pounds).
- **Processed:** `data/processed/rfr_clean.csv` (1,115 rows × 19 columns), `data/processed/cleaning_log.csv`.

### Column dictionary (processed file)
`date, year, month, day, weekday` (derived from date), `weekday_reported` (original, disagrees by one day), `hour, time_of_day, semester, dining_hall, food_group, food_group_original, food_item, storage, uses_pan` (0/1), `quantity`, `log_quantity` (log1p), `is_outlier` (> Q3 + 3·IQR, kept), `high_surplus` (quantity ≥ 4.1, top 25%).

### Cleaning summary (see notebook 01)
Columns renamed; corrupted `Timestamp`/`Todays Date` dropped and `date` rebuilt from year/month/day; 7 duplicates, 3 missing quantities, 7 zero quantities and 1 count-not-weight entry removed; storage/hall/food-group labels standardised (36 food-group labels → 9); `Size of Pans` (85% empty) dropped; outliers flagged, not removed.

## Files (run in this order)
| File | Content |
|---|---|
| `01_Data_Understanding_and_Cleaning.ipynb` | problem definition, data collection, understanding, cleaning |
| `02_EDA_and_Visualization.ipynb` | EDA with Matplotlib / Seaborn |
| `03_Modeling_and_Evaluation.ipynb` | scikit-learn regression + classification, evaluation, robustness check |
| `Lab07_Pandas_FoodBridge_RFR.ipynb` | Lab 7 – all problems + final challenge |
| `Lab08_Matplotlib_FoodBridge_RFR.ipynb` | Lab 8 – all 8 problems |

Run: `pip install pandas numpy matplotlib seaborn scikit-learn jupyter`, then open the notebooks from this folder (paths are relative to it).

## Key results
- Dining hall explains most of the variation in quantity; Fulbright is the main source by volume, Brough produces rare very large lots; surplus follows the academic calendar.
- Random Forest regression: test R² ≈ 0.28 (baseline 0), error ≈ 1.6 vs 1.9 units; classifier recall ≈ 0.74, ROC-AUC ≈ 0.75.
- Limitation: trained on 2018 only, the model does not predict 2019 (R² ≈ −0.05); one US organisation; unit and weekday uncertainty.
