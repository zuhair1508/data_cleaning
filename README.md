# DeepClean

DeepClean is a lightweight, opinionated data preprocessing utility designed to **clean, standardize, and prepare tabular data for machine learning workflows**. It wraps common data-cleaning steps into a single, reusable class with a built-in processing report for transparency.

The goal is not to replace full-featured pipelines (e.g. `sklearn.Pipeline`), but to provide a **fast, pragmatic cleaner** for exploratory work, prototyping, and small-to-medium ML projects.

---

## Features

DeepClean performs the following steps:

- Remove duplicate rows
- Handle missing values (numeric + categorical)
- Detect and remove outliers using Z-score
- One-hot encode categorical variables
- Engineer date-based features (year, month, day)
- Scale numeric features
- Generate a cleaning report for traceability

All operations are performed on a copy of the input DataFrame.

---

## Installation

DeepClean relies on common Python data science libraries:

```bash
pip install pandas numpy scikit-learn scipy
```

---

## Usage

### Basic Example

```python
import pandas as pd
from deepclean import DeepClean

# Load your data
df = pd.read_csv("data.csv")

cleaner = DeepClean(df)
clean_df, report = cleaner.clean()

print(clean_df.head())
print(report)
```

---

## Class Overview

### `DeepClean(df)`

Initializes the cleaner with a pandas DataFrame.

- **Parameters**:
  - `df` (`pd.DataFrame`): Input dataset

---

## Methods

### `remove_duplicates()`

Removes duplicate rows from the dataset.

- Updates report with number of rows removed

---

### `handle_missing(strategy="mean")`

Handles missing values:

- Numeric columns → imputed using the specified strategy (default: `mean`)
- Categorical columns → imputed using `most_frequent`

- **Parameters**:
  - `strategy` (str): Imputation strategy for numeric columns (`mean`, `median`, etc.)

---

### `remove_outliers(z_thresh=3)`

Removes rows containing outliers based on Z-score for numeric columns.

- **Parameters**:
  - `z_thresh` (int | float): Z-score threshold (default: `3`)

> Rows exceeding the threshold in *any* numeric column are removed.

---

### `encode_categoricals()`

Encodes categorical (`object`) columns using **One-Hot Encoding**:

- Drops the first category to avoid multicollinearity
- Produces dense output

---

### `process_dates(date_cols)`

Extracts date features from datetime columns:

For each date column:
- `<col>_year`
- `<col>_month`
- `<col>_day`

Original date columns are dropped.

- **Parameters**:
  - `date_cols` (list[str]): List of datetime columns

---

### `scale(method="standard")`

Scales numeric features:

- `standard` → `StandardScaler`
- any other value → `MinMaxScaler`

- **Parameters**:
  - `method` (str): Scaling method

---

### `clean()`

Runs the full cleaning pipeline in the following order:

1. Remove duplicates
2. Handle missing values
3. Remove outliers
4. Encode categoricals
5. Process date columns (`joined`)
6. Scale numeric features

- **Returns**:
  - `clean_df` (`pd.DataFrame`): Cleaned dataset
  - `report` (`dict`): Summary of cleaning actions

---

## Cleaning Report

The `report` dictionary tracks what happened during cleaning:

```python
{
  'duplicates_removed': 12,
  'missing_handled': 'mean for numerics, most_frequent for categorical',
  'outliers_removed': 5,
  'categorical_encoded': ['city', 'gender'],
  'date_features_engineered': ['joined'],
  'scaling': 'standard'
}
```

This makes preprocessing decisions **explicit and auditable**.

---

## Assumptions & Limitations

- Date columns must already be converted to `datetime`
- Outlier removal is aggressive (row-level filtering)
- No support for:
  - Text data
  - Target leakage protection
  - Train/test split awareness

DeepClean is best suited for **early-stage ML experimentation**.

---

## Roadmap (Optional Ideas)

- Sklearn-compatible `fit/transform`
- Config-driven pipelines (YAML / JSON)
- Column-wise strategy customization
- Logging instead of in-memory reports

---

## License

MIT License

---

## Author

Built for practical ML workflows and rapid experimentation.

