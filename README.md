
# Pharmaceutical Drug Sales Analytics

### Serbian Pharmacy Chain · 8 Drug Categories · 2014–2019

End-to-end analytics pipeline to identify seasonal demand patterns, structural trends, and supply anomalies — and forecast monthly drug demand to support procurement decisions.

---

## Business Questions

1. Which drug categories drive the most revenue?
2. Which categories are growing vs declining over time?
3. When should the pharmacy increase stock for each drug?
4. Are there anomalous periods that need investigation?

---

## Dataset

| Property             | Value                            |
| -------------------- | -------------------------------- |
| Source               | Kaggle — Pharmacy Sales Dataset |
| Period               | January 2014 – October 2019     |
| Granularity          | Hourly, Daily, Weekly, Monthly   |
| Drug categories      | 8                                |
| Primary dataset used | Monthly (70 records)             |

| Code  | Drug            | Clinical Use         |
| ----- | --------------- | -------------------- |
| N02BE | Paracetamol     | Fever, pain relief   |
| N05B  | Anxiolytics     | Anxiety              |
| R03   | Bronchodilators | Asthma, respiratory  |
| M01AB | Diclofenac      | Anti-inflammatory    |
| M01AE | Ibuprofen       | Pain, inflammation   |
| N02BA | Aspirin         | Pain, blood thinning |
| R06   | Antihistamines  | Allergies            |
| N05C  | Hypnotics       | Sleep disorders      |

---

## Pipeline

**Section 1 — SQL Analysis (SQLite)**

* Revenue concentration by drug category
* Year-over-year sales trend per category
* Anomaly investigation: Paracetamol 2017 crash
* Average monthly demand per drug (seasonal baseline)

**Section 2 — EDA & Visualisation**

* Total sales volume ranking
* 6-year monthly trend lines
* Normalised seasonality heatmap
* Year-over-year bar charts per drug

**Section 3 — Stock Alert System**

* Normalised seasonal scores per drug per month
* Rule-based alert: months above 0.65 threshold flagged for stock increase
* Procurement calendar output per drug

**Section 4 — Demand Forecasting (Random Forest)**

* Feature engineering: lag_1, lag_3, rolling_3, month, year
* One Random Forest Regressor trained per drug
* Evaluated on last 12 months (hold-out)
* Feature importance analysis for top drug

---

## Key Findings

**Revenue:**

* Paracetamol accounts for ~50% of total sales volume
* Top 2 drugs (Paracetamol + Anxiolytics) = ~65% of total units
* Hypnotics contributes less than 1% — low strategic priority

**Trends:**

* Bronchodilators is the only category with consistent year-over-year growth
* Anxiolytics declining every year since 2014 — structural, not seasonal
* Most categories peaked in 2016 then declined

**Seasonality:**

| Drug            | Peak Month(s) | Reason                   |
| --------------- | ------------- | ------------------------ |
| Paracetamol     | October       | Pre-winter flu season    |
| Antihistamines  | May           | Spring allergy season    |
| Bronchodilators | December      | Cold weather respiratory |
| Anxiolytics     | December      | Year-end stress          |
| Diclofenac      | July–August  | Summer inflammation      |

**Anomaly Detected:**
Near-zero Paracetamol sales in Jan–Mar 2017 — not seasonal (every other year is normal). Flagged as probable supply chain disruption. Business implication: maintain 2-month safety stock and secondary supplier contract for high-volume drugs.

---

## Business Recommendations

1. **Stock up Paracetamol** from September — demand peaks in October
2. **Stock up Antihistamines** from March — demand peaks in May
3. **Stock up Bronchodilators** from November — demand peaks in December
4. **Reduce shelf allocation** for Hypnotics — consistent decline, under 1% of volume
5. **Investigate 2017 supply gap** — implement safety stock policy for Paracetamol

---

## Project Structure

```
pharma-rep-analytics/
├── pharmacutecal_analysis.ipynb   # Main analysis notebook
├── data/                          # CSVs — not tracked in git
│   ├── salesmonthly.csv
│   ├── salesdaily.csv
│   ├── salesweekly.csv
│   └── saleshourly.csv
├── output/                        # Generated plots — not tracked in git
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Tech Stack

Python 3.12 · pandas · numpy · scikit-learn · SQLite3 · matplotlib · seaborn
