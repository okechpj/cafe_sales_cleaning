# Cafe Sales Data Cleaning Project

## Project Description
This project focuses on cleaning a dirty cafe sales dataset to prepare it for analysis. The dataset contains various issues such as incorrect data types, missing values, and inconsistent entries, which are addressed through a series of data cleaning steps.

## Setup
To run this notebook, you need to have Python and Pandas library installed


You can install these using pip:
```bash
pip install pandas 
```

Additionally, to download the dataset directly from Kaggle, you'll need to install the Kaggle API and configure your API key. Follow the instructions in the notebook cells related to 'Kaggle API Authentication' and 'Downloading a Dataset using Kaggle API'.

## Data Cleaning Steps
The following steps were performed to clean the `dirty_cafe_sales.csv` dataset:

### 1. Convert Columns to Correct Datatypes
- `Quantity`: Converted from `object` to nullable `Int64`, coercing errors to `NaN`.
- `Price Per Unit`: Converted from `object` to `float`, coercing errors to `NaN`.
- `Total Spent`: Converted from `object` to `float`, coercing errors to `NaN`.
- `Transaction Date`: Converted from `object` to `datetime`, coercing errors to `NaN`.

### 2. Handle Missing Values
- **Item Column**: 'ERROR' and 'UNKNOWN' string values were replaced with `NaN`, and then `NaN` values were forward-filled.
- **Quantity Column**: `NaN` values were forward-filled.
- **Price Per Unit Column**: Missing values were filled by grouping items and using the mode price for each item type.
- **Total Spent Column**: Missing values were calculated by multiplying 'Quantity' and 'Price Per Unit'.
- **Payment Method Column**: 'ERROR' and 'UNKNOWN' string values were replaced with `NaN`, followed by a forward fill (`ffill`) and then a backward fill (`bfill`) to ensure all missing values are imputed.
- **Location Column**: `NaN`, 'ERROR', and 'UNKNOWN' values were replaced with the string 'Unknown' to standardize unidentifiable locations.
- **Transaction Date Column**: Missing date entries were filled using a combination of forward fill (`ffill`) and backward fill (`bfill`).

### 3. Deal with Duplicates
- Checked for and confirmed no duplicate rows were present in the dataset.

### 4. Standardize Column Names
- Column names were stripped of extra spaces, converted to lowercase, special characters were removed, and spaces were replaced with underscores for consistency and ease of use.

## Usage
After running all the cells in the Jupyter notebook, a cleaned dataset named `cleaned_cafe_dataset.csv` will be saved to your working directory.