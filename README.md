# RetainAI — Company A Telecom Churn PoC

**GCI World 2026 September Final Assignment** (Matsuo-Iwasawa Lab, University of Tokyo)

A reproducible telecom churn prediction and retention ROI simulation project built on **Company A**'s 100,000-customer dataset using **XGBoost**, paired with an executive slide deck (15 slides, PDF & interactive HTML), a one-click Google Colab notebook, and a 5,000-trial **Monte Carlo** interactive simulator.

---

## Repository Contents

| File | Description |
| --- | --- |
| `RetainAI_Executive_Deck_EN.pdf` | Final 15-slide executive presentation (Omnicampus submission format, ≤ 15 slides) |
| `RetainAI_Executive_Deck_EN.html` | Interactive HTML version of the 15-slide English executive deck (Edit Mode, Speaker Notes, Overview, Live ROI sliders) |
| `GCI_2026_Final_Assignment_RetainAI.html` | 14-slide interactive HTML presentation |
| `RetainAI_Slides.pdf` | 14-slide PDF version of the initial deck |
| `RetainAI_Interactive_Simulation.html` | Self-contained 5,000-trial Monte Carlo & 12-month ROI interactive simulator (zero external CDN dependencies) |
| `RetainAI_Final_Assignment_Colab_Ready.ipynb` | One-click Google Colab notebook (auto-mounts Drive, locates `Client.csv`/`Record.csv`, installs `xgboost` if needed) |
| `RetainAI_Final_Assignment.ipynb` | Standalone Jupyter notebook matching the Company A pipeline |
| `References_List.txt` | Full list of primary course sources, external market benchmarks, and AI attribution reminder |
| `RetainAI_GCI_2026_Project.zip` | Bundled archive of the initial project package |

---

## Model & Verified Performance

- **Dataset:** `Client.csv` (100,000 × 50) + `Record.csv` (100,000 × 51) merged into 100,000 × 100 columns (`98` features after dropping `Customer_ID` and label-encoding 21 categorical columns).
- **Target (`churn`, 31–60 days post-observation):** Stayed `50,438` (`50.44%`) | Churned `49,562` (`49.56%`).
- **Model:** `XGBClassifier(n_estimators=300, learning_rate=0.05, max_depth=6, eval_metric='logloss', random_state=42)` on a stratified 70/30 split (`70,000` train / `30,000` test).
- **Evaluation Metrics (`n = 30,000` test set):**
  - **Accuracy:** `63.68%` (`0.6368`)
  - **Precision:** `63.06%` (`0.6306`)
  - **Recall (Churn):** `64.50%` (`0.6450`)
  - **Specificity:** `62.87%` (`0.6287`)
  - **F1-Score:** `0.6377`
  - **Confusion Matrix:** `TN = 9,513` | `FP = 5,618` | `FN = 5,279` | `TP = 9,590`

---

## Monte Carlo Simulation Summary (5,000 Trials, 100K Scale)

Assumptions: Save rate `triangular(10%, 30%, 20%)`, offer cost `uniform($30, $50)`, ARPU `max($25, gauss($50, $5))`, recovered tenure `triangular(10, 18, 14)` months.

- **Mean Net Impact:** `+$2,460,184`
- **Median (P50):** `+$2,372,337` (Median ROI: `1.18x`, Median Break-Even Save Rate: `9.08%`)
- **P10 (Conservative):** `+$1,006,147`
- **P90 (Optimistic):** `+$4,053,201`
- **Probability of Profit > $0:** `99.40%`

---

## How to Run the Notebook

1. Upload `Client.csv` and `Record.csv` from the course dataset to your Google Drive (or have them ready to upload when prompted).
2. Open `RetainAI_Final_Assignment_Colab_Ready.ipynb` in **Google Colab**.
3. Run all cells (`Runtime → Run all`). The notebook automatically mounts Google Drive, locates the CSV files, installs `xgboost` if missing, trains the baseline model, computes metrics, and plots feature importance.

---

## References

See `References_List.txt` for full citations. Key external benchmarks:
- [CallingAgency — Telecom Industry Statistics 2026](https://callingagency.com/benchmarks-and-resources/telecom-industry-statistics/)
- [S&P Global Market Intelligence (Feb 2026) — US Broadband Monthly Churn](https://www.spglobal.com/market-intelligence/en/news-insights/research/2026/02/us-broadband-monthly-churn-hits-one-point-three-percent)
- [Regulr / Statista — Customer Churn Rate by Industry](https://regulr.ai/blog/customer-churn-rate-by-industry)
- [Sequential Tech (Sep 2026) — Telecom Churn Reduction ROI Guide](https://www.sequentialtech.com/blog/telecom-churn-reduction-outsourcing/)
- [Cydcor / Bain & Company (Jul 2026) — Acquisition vs. Retention Costs](https://www.cydcor.com/media/blogs/customer-acquisition-and-retention-strategies-cdr)
