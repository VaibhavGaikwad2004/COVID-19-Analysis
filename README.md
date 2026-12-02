# COVID-19 Data Analysis and Forecasting

## Project Overview

This project analyzes the global impact of COVID-19 using Python, Pandas, Plotly, and Facebook Prophet.

The objective is to explore COVID-19 infection, death, and recovery trends across countries and WHO regions, analyze India's situation, and forecast global confirmed cases for the next seven days using time-series forecasting.

## Objectives

- Analyze global COVID-19 cases, deaths, recoveries, and active cases.
- Identify the countries most affected by COVID-19.
- Examine daily and cumulative infection trends.
- Analyze India's COVID-19 situation.
- Compare COVID-19 statistics across WHO regions.
- Forecast global confirmed cases for seven days using Facebook Prophet.

## Dataset

- **Records:** 49,068
- **Columns:** 10
- **Countries/Regions:** 187
- **Date range:** January 22, 2020 – July 27, 2020

The dataset contains country-level and province/state-level COVID-19 information, including confirmed cases, deaths, recoveries, and active cases.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Plotly
- Facebook Prophet
- Scikit-learn

## Project Workflow

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Global COVID-19 trend analysis
5. Country-level analysis
6. India-specific analysis
7. WHO region comparison
8. Daily new cases calculation
9. Time-series forecasting using Facebook Prophet
10. Forecast evaluation using MAE and RMSE

## Key Findings

- The United States recorded the highest number of confirmed cases in the dataset's final reporting date.
- The Americas had the highest total confirmed cases and deaths among WHO regions.
- Europe recorded the highest death rate among WHO regions.
- India recorded 1,480,073 confirmed cases by July 27, 2020.
- The highest daily increase in global confirmed cases was 282,756 on July 23, 2020.

## Forecasting

Facebook Prophet was used to forecast global cumulative confirmed cases for the seven days following July 27, 2020.

**Forecast period:** July 28 – August 3, 2020

**Predicted confirmed cases on August 3, 2020:** 17,558,912

### Model Evaluation

The model was evaluated on a seven-day holdout test set.

| Metric | Result |
|---|---:|
| MAE | 634,125.35 |
| RMSE | 649,281.05 |

The model underpredicted the rapidly increasing confirmed cases during the test period. These results indicate that the baseline model has room for improvement.

## Project Structure

```text
COVID-19-Analysis/
├── Dataset/
├── Notebook/
│   └── COVID_19_Analysis.ipynb
├── Outputs/
├── README.md
└── requirements.txt
```

## Limitations

- The dataset covers only January 22 to July 27, 2020.
- Forecasts are historical predictions, not current COVID-19 estimates.
- The forecasting model uses a relatively short seven-day test period.
- Reporting delays and changes in case counts may affect forecasting performance.
- The analysis identifies trends and associations, not causal relationships.

## Conclusion

This project demonstrates the use of Python for data cleaning, exploratory data analysis, interactive visualization, and time-series forecasting. It provides insights into the global spread of COVID-19 and illustrates how historical data can be used to build a baseline forecasting model.