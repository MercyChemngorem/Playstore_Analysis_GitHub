# Google Play Store App Analysis

This project uses a historical Google Play Store snapshot to assess which Android app categories a startup should explore and whether to test a free or paid launch.

[Open the interactive Tableau Public dashboard](https://public.tableau.com/app/profile/mercy.chemngorem/viz/PlaystoreAnalysis_17971153827570/MarketOverview)

![Market Overview dashboard](images/market_overview.jpg)

## Repository files

| File | Contents |
| --- | --- |
| `play_store_analysis.ipynb` | CRISP-DM workflow, including PySpark profiling and cleaning, validation, and Pandas analysis. |
| `google_play_store_dataset.csv` | Raw dataset with 10,841 records. |
| `google_play_store_cleaned.csv` | Clean dataset with 9,730 app and category records. |
| `Playstore_Analysis.twbx` | Tableau workbook with its embedded extract. |
| `images/` | Published Market Overview, Quality and Engagement, and Pricing Strategy screenshots. |

## Run the analysis

Install Python, Java, and the notebook dependencies. The original run used Java 21 and PySpark 4.0.2.

```bash
python -m pip install "pyspark==4.0.2" pandas matplotlib jupyterlab
jupyter lab
```

Open `play_store_analysis.ipynb` and run all cells with the raw CSV in the same directory. The notebook recreates `google_play_store_cleaned.csv`. Open the packaged workbook in Tableau to explore the dashboard locally.

## Findings

- Entertainment had the highest share of listings meeting the 100,000 install benchmark among categories with at least 50 listings. Education had lower concentration and was the first category recommended for further research.
- Free listings met the benchmark more often in all 15 categories with sufficient free and paid listings. This supports testing a free pilot before deciding on a pricing model.
- Install bands represent lower bounds, and missing ratings were kept blank. The findings describe a historical snapshot.

## Data source

[Yusuf Delikkaya, Google Play Store Apps Dataset on Kaggle](https://www.kaggle.com/datasets/yusufdelikkaya/google-play-store-apps-dataset)
