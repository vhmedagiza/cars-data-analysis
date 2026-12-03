# Cars Data Analysis

Exploratory data analysis (EDA) of a cars dataset using Python, Pandas and Matplotlib. The goal is to find what drives fuel economy (MPG) and how it changed over time.

## Dataset

`cars.csv`: 406 cars, model years 1970-1982, 10 columns.

| Column | Description |
|---|---|
| Car | Car name |
| MPG | Miles per gallon (fuel economy) |
| Cylinders | Number of cylinders |
| Displacement | Engine displacement |
| Horsepower | Engine power |
| Weight | Car weight |
| Acceleration | Time to accelerate (higher = slower) |
| Model | Model year |
| Origin | Country of origin (US, Europe, Japan) |
| Origin Model | Origin and model year combined |

## What the notebook covers

1. Importing the data with Pandas
2. Data cleaning
   - No null values and no duplicate rows were found
   - 8 zero values in `MPG` were placeholders for missing data and were replaced with the column mean
3. Descriptive statistics and outlier detection (IQR method)
4. EDA summary (counts and averages by origin and cylinders)
5. Correlation analysis
6. Six visualizations (Matplotlib)
   - Correlation heatmap
   - MPG distribution
   - Weight vs MPG by origin
   - Average MPG by origin
   - Average MPG by model year
   - Horsepower by number of cylinders
7. Insights and recommendations

## Key findings

- Weight is the strongest driver of fuel economy (correlation with MPG = -0.82). Displacement (-0.79), cylinders (-0.76) and horsepower (-0.76) follow the same pattern.
- Average MPG by origin: Japan 30.45, Europe 27.69, US 20.14.
- Average MPG by cylinders: 4-cylinder 29.20 vs 8-cylinder 15.34.
- Average MPG rose from 18.61 to 31.71 between 1970 and 1982 (about +70%).

## Limitations

- Correlation does not imply causation.
- The data only covers 1970-1982, so the results may not apply to modern cars.

## Files

- `mini_project_cars.ipynb`: the full analysis
- `cars.csv`: the dataset
- `README.md`: this file

## How to run

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook mini_project_cars.ipynb
```

Keep `cars.csv` in the same folder as the notebook.

## Tools

Python, Pandas, NumPy, Matplotlib, Jupyter Notebook
