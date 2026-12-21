# Data

The two raw files are too large for GitHub, so they are not in this repo. The processed files the charts use are already here. You only need the steps below if you want to rebuild them from the raw data.

## 1. Download the raw data

1. Go to [United States Baby Names Count](https://www.kaggle.com/datasets/thedevastator/united-states-baby-names-count?resource=download) on Kaggle.
2. Click **Download** and unzip the file.
3. Put these two files in this `data/` folder:
   - `baby-names-national.csv`
   - `baby-names-state.csv`

## 2. Process the data

Run these two notebooks from the repo root, in this order:

1. [`make_top_names_national.ipynb`](../make_top_names_national.ipynb) creates `top_names_national.csv`
2. [`make_state_map_data.ipynb`](../make_state_map_data.ipynb) creates `state_top5.csv` and `state_name_rates.csv`

The second notebook needs the output of the first. When both are done, the charts in `altair/` and `observable/` can load their data.
