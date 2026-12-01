# AI-work

# White Wine Quality

## Run the notebook

1. Open the [White Wine Quality notebook](https://colab.research.google.com/drive/18MIHcWDgO1lAmXFrFXwrVsEOv5L5Ol3u) or upload the included `.ipynb` file to Google Colab.
2. Connect to a Python 3 runtime and select **Runtime → Run all**. The notebook uses pandas, matplotlib and scikit-learn.
3. The first cell loads `winequality-white.csv` directly from UCI and should report **4,898 rows and 12 columns**. This requires internet access. To use the included CSV instead, upload it through Colab's Files panel and set `url = "/content/winequality-white.csv"` in the first cell. Keep `sep=";"` because the file is semicolon-delimited.

The notebook produces a quality-score chart, test MAE and RMSE for the median baseline, linear regression and tuned random forest, and training-data box plots and medians for alcohol and volatile acidity.

## Dataset

Cortez, P., Cerdeira, A., Almeida, F., Matos, T. and Reis, J. (2009). *Wine Quality*. UCI Machine Learning Repository. The white wine file is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. [Dataset and licence](
