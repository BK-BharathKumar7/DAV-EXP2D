# Iris Dataset Analysis and Visualization

## Project Overview

This project demonstrates basic **data analysis and data visualization** using the famous Iris dataset.

The Python program uses:
- **Pandas** for DataFrame creation and data analysis.
- **Seaborn** for statistical visualization.
- **Matplotlib** for plotting graphs.
- **Scikit-learn** to load the built-in Iris dataset.

The program analyzes the measurements of iris flowers and compares the three species:
- Setosa
- Versicolor
- Virginica

## Project Structure

```text
iris_analysis_project/
│
├── iris.csv
├── requirements.txt
└── README.md
```

The Python program can be saved as:

```text
iris_analysis.py
```

and placed in the same folder.

## Dataset

The Iris dataset contains **150 flower samples** with four numerical features:

| Feature | Description |
|---|---|
| sepal length (cm) | Length of the sepal |
| sepal width (cm) | Width of the sepal |
| petal length (cm) | Length of the petal |
| petal width (cm) | Width of the petal |
| species | Type of iris flower |

There are three species:
- Setosa
- Versicolor
- Virginica

Each species contains 50 samples.

## Libraries Used

### 1. Pandas

Used for:
- Creating the DataFrame
- Displaying information
- Calculating summary statistics
- Counting species

### 2. Seaborn

Used for:
- Box plots
- Pair plots
- Comparing features across species

### 3. Matplotlib

Used for:
- Histograms
- Plot titles
- Displaying graphs

### 4. Scikit-learn

Used to load the built-in Iris dataset using:

```python
from sklearn.datasets import load_iris
```

## Installation

Make sure Python is installed.

Install all required libraries using:

```bash
pip install -r requirements.txt
```

## How to Run

1. Save the Python program as `iris_analysis.py`.
2. Keep it in the same folder as the project files.
3. Open Command Prompt or Terminal in the project folder.
4. Run:

```bash
python iris_analysis.py
```

## Analysis Performed

### 1. Basic Information

The program uses:

```python
df.info()
```

This displays:
- Number of rows
- Number of columns
- Column names
- Data types
- Non-null values
- Memory usage

### 2. Summary Statistics

The program uses:

```python
df.describe()
```

This provides:
- Count
- Mean
- Standard deviation
- Minimum
- 25th percentile
- Median
- 75th percentile
- Maximum

### 3. Species Count

The program uses:

```python
df["species"].value_counts()
```

This shows how many samples belong to each iris species.

Expected result:

```text
setosa        50
versicolor    50
virginica     50
```

### 4. Feature Distribution

The program creates histograms for:
- Sepal length
- Sepal width
- Petal length
- Petal width

These graphs help understand how the values are distributed.

### 5. Box Plot

The box plot compares **sepal length** between the three species.

It helps identify:
- Median
- Spread
- Minimum and maximum values
- Possible outliers
- Differences between species

### 6. Pair Plot

The pair plot compares all numerical features.

It helps identify:
- Relationships between features
- Feature distributions
- Differences between species
- Possible clustering patterns

## Important Observation

The Iris dataset generally shows that **petal length and petal width** provide strong separation between the three species, especially between Setosa and the other two species.

## Technologies Used

- Python
- Pandas
- Seaborn
- Matplotlib
- Scikit-learn
- CSV

## Input Dataset

The project includes `iris.csv` containing all 150 Iris samples.

The current Python program loads the dataset directly using Scikit-learn's built-in Iris dataset. The CSV file is provided as a separate dataset file for reference, inspection, or future CSV-based versions of the program.

## Expected Output

The program displays:

```text
Basic Information:
<class 'pandas.core.frame.DataFrame'>
...

Summary Statistics:
...

Species Count:
setosa        50
versicolor    50
virginica     50
```

It also displays three types of visualizations:

1. Feature Distribution Histograms
2. Sepal Length Box Plot
3. Iris Feature Pair Plot

## Requirements

The required packages are listed in `requirements.txt`:

```text
pandas
seaborn
matplotlib
scikit-learn
```

Install them with:

```bash
pip install -r requirements.txt
```

## Conclusion

This project demonstrates how Python libraries can be used together for basic data analysis and visualization. Pandas handles the data, Scikit-learn provides the dataset, and Matplotlib and Seaborn create useful visualizations for understanding the Iris dataset.
