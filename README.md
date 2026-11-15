# House Prices Preprocessing

A data preparation pipeline for the Kaggle [House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques) dataset. The notebook takes the raw training and test files and produces clean, fully numeric, model-ready tables.

## Pipeline

1. **Data loading and inspection**: 1,460 training rows and 1,459 test rows with about 80 columns
2. **Memory optimisation**: converting column types to reduce memory use
3. **Data cleaning**: handling missing values
4. **Outlier removal**
5. **Exploratory data analysis** with Matplotlib and Seaborn
6. **Feature engineering**
7. **Encoding** of categorical variables
8. **Final check**: train and test end with the same 329 features

## Run it

The notebook was written in Google Colab and reads the data from Google Drive.

1. Download `train.csv` and `test.csv` from the Kaggle competition page.
2. Open `house_prices_preprocessing.ipynb` in Colab or Jupyter.
3. Update the two `read_csv` paths to point at your copies of the files (and remove the Drive mount cell if you run it locally).
4. Run all cells.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Tech stack

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn

## Author

Ahmed Srour — [@eng-Ahmed2004](https://github.com/eng-Ahmed2004)
