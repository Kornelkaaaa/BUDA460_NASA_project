# Predicting Geomagnetic Storms from Solar Events and Images

BUDA 460 final project by Kornelia Buszka. Can public NASA data warn businesses 48 hours before a geomagnetic storm (Kp ≥ 5)?

The notebook `storm_forecast_from_colab.ipynb` downloads NASA data, builds the features, trains all models and saves every figure and result table. It is saved with the outputs of a full run in Google Colab, so you can read the results without running it.

## Files

| File | What it is |
| --- | --- |
| `storm_forecast_from_colab.ipynb` | The full analysis, with outputs from the Colab run |
| `Geomagnetic Storm Forecast (filled).pptx` | Final presentation with results, charts and speaker notes |
| `Geomagnetic Storm Forecast.pptx` | Presentation template before results were added |
| `requirements.txt` | Python packages |

## Results (test years 2023 onwards)

| Model | PR-AUC | Storms caught |
| --- | --- | --- |
| **CNN + LSTM fusion (events + images)** | **0.248** | **91 of 149** |
| LSTM (events) | 0.200 | 99 of 149 |
| Logistic regression | 0.179 | 70 of 149 |
| XGBoost | 0.175 | 26 of 149 |
| 1D-CNN (events) | 0.158 | 66 of 149 |
| Image CNN (ResNet-18 features) | 0.148 | 59 of 149 |
| Random guess | 0.104 | — |

- Only 6.3% of days come right before a storm, so models are judged on PR-AUC and storm recall, never accuracy.
- Adding solar images to the event sequence raised PR-AUC from 0.20 to 0.25.
- Class weights were the most useful imbalance fix. A threshold tuned on the validation years balanced recall and false alarms.
- With an illustrative cost of 10 per missed storm and 1 per false alarm, the fusion model cuts storm cost by 32% compared with no warning.

## How to run

**Google Colab (easiest):** upload the notebook to [Colab](https://colab.research.google.com) and choose **Runtime → Run all**.

**On your own computer:**

```
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Open the notebook and choose **Run → Run All Cells**. In VS Code, pick the `.venv` Python kernel.

No NASA API key is needed. The first run downloads:

- DONKI solar events from NASA (a few minutes; requested in 60-day chunks with automatic retries, because the server rejects longer ranges and sometimes throttles), and
- about 12,000 solar images from NASA Helioviewer (roughly 1 to 3 hours). Downloads resume where they stopped, so you can stop and restart safely.

Later runs reuse the `data/` folder and take about 10 to 20 minutes. The image steps need a fair amount of memory; close other programs if the run is stopped for low memory.

**Short on time?** Set `USE_IMAGES = False` in the first code cell to skip the images and run only the event-based models (a few minutes).

## What you get

Everything lands in `outputs/`:

| File | What it holds |
| --- | --- |
| `results_summary.json` | All key numbers for the report (class balance, model scores, ablation, costs) |
| `model_results_test.csv` | Every model's scores on the test years |
| `imbalance_ablation_test.csv` | The five imbalance variants |
| `cost_table.csv` | Missed storms, false alarms and cost per model |
| `events_per_year.csv` | Event counts per year |
| `figures/*.png` | All charts for the report and slides |

## Settings you might change

At the top of the notebook: `WINDOW_DAYS` (history length), `HORIZON_DAYS` (warning time), `TRAIN_END` / `VAL_END` (split years), `IMAGE_WORKERS` (parallel downloads; lower it if Helioviewer returns errors), `COST_MISSED_STORM` / `COST_FALSE_ALARM` (business costs).

## Data

- [NASA DONKI](https://ccmc.gsfc.nasa.gov/tools/DONKI/) (Community Coordinated Modeling Center): solar flares, CMEs, particle events, shocks, high-speed streams and geomagnetic storms.
- [NASA Helioviewer API](https://api.helioviewer.org/): daily SDO AIA 193 Å images and HMI magnetograms.
