# Final AQI Project: Aizawl City Air Quality Analysis (2021-2024)

## 🎯 Project Overview

**Objective**: Quantitatively understand the relationship between air quality (AQI & pollutant concentrations) and meteorological drivers in Aizawl city for 2021-2024. Test hypotheses about how weather (wind, temperature, humidity, rainfall) influences pollution levels and seasonal peaks. Predict pollutant (PM2.5, PM10) concentrations for 7 days.

**Author**: Nishant Kumar  
**Data Source**: CPCB NAMP/AQI Bulletin Archive  
**Analysis Period**: 2021-2024  
**City**: Aizawl, Mizoram, India

## 📊 Project Structure

```
final-project/
├── data/                           # Raw and cleaned datasets
│   ├── City_wise_raw_data_1Day_2021_Aizawl_1Day.csv
│   ├── City_wise_raw_data_1Day_2022_Aizawl_1Day.csv
│   ├── City_wise_raw_data_1Day_2023_Aizawl_1Day.csv
│   ├── City_wise_raw_data_1Day_2024_Aizawl_1Day.csv
│   └── aizawl_air_quality_cleaned.csv
├── notebooks/                      # Jupyter notebooks for analysis
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   └── 03_statistical_analysis.ipynb
├── visualizations/                 # Generated plots and charts
├── results/                        # Analysis results and outputs
├── reports/                        # Final report and documentation
├── presentations/                  # Presentation materials
├── requirements.txt                # Python dependencies
└── README.md                       # This file
```

## 🔧 Tools & Environment

- **Platform**: Google Colab (recommended) or Jupyter Notebook
- **Python Stack**: 
  - pandas, numpy (data manipulation)
  - matplotlib, seaborn, plotly (visualization)
  - scikit-learn, statsmodels (analysis)
- **Version Control**: GitHub or Google Drive

## 📋 Workflow

### 1. Data Preprocessing (`01_data_preprocessing.ipynb`)
- Load and combine 4 years of CPCB data
- Handle missing values (drop rows/columns with >50-70% missing data)
- Clean negative values and outliers
- Create time-based features (season, month, day of week)
- Save cleaned dataset

### 2. Exploratory Data Analysis (`02_exploratory_data_analysis.ipynb`)
- Time-series plots for daily/monthly AQI and pollutant trends
- Seasonal decomposition and peak identification
- Boxplots for seasonal comparisons
- Correlation analysis between pollutants and meteorological variables
- Data quality assessment

### 3. Statistical Analysis (`03_statistical_analysis.ipynb`)
- Spearman and Pearson correlation analysis
- Regression modeling: pollutant ~ wind + temp + RH + rainfall
- ANN model for 7-day PM2.5/PM10 prediction
- Feature importance analysis
- Model validation and diagnostics

## 📈 Key Analysis Areas

### Air Quality Parameters
- **PM2.5** (µg/m³) - Fine particulate matter
- **PM10** (µg/m³) - Coarse particulate matter
- **NO2** (µg/m³) - Nitrogen dioxide
- **SO2** (µg/m³) - Sulfur dioxide
- **CO** (mg/m³) - Carbon monoxide
- **Ozone** (µg/m³) - Ground-level ozone

### Meteorological Parameters
- **AT** (°C) - Ambient temperature
- **RH** (%) - Relative humidity
- **WS** (m/s) - Wind speed
- **WD** (deg) - Wind direction
- **RF** (mm) - Rainfall
- **SR** (W/m²) - Solar radiation
- **BP** (mmHg) - Barometric pressure

## 🎯 Expected Deliverables

1. **Cleaned Dataset** - Merged AQI + meteorology data (CSV)
2. **EDA Visualizations** - Time-series, seasonal boxplots, correlation matrix
3. **Analytical Results** - Correlation tables, regression outputs, feature importances
4. **Short Report** (2-4 pages) - Objectives, methods, key findings, limitations
5. **Presentation Deck** (8-10 slides) - 7-minute presentation + 3-minute Q&A

## 📊 Grading Criteria (100 points)

- **Data Quality & Preprocessing**: 20 points
- **EDA & Visual Clarity**: 20 points
- **Analysis Rigor (models/statistics)**: 25 points
- **Interpretation & Discussion**: 20 points
- **Presentation & Teamwork**: 15 points

## 🚀 Quick Start

1. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Run Analysis**:
   - Execute notebooks in order: 01 → 02 → 03
   - Each notebook builds upon the previous one

3. **View Results**:
   - Check `visualizations/` for generated plots
   - Review `results/` for analysis outputs

## 📝 Key Research Questions

1. How do meteorological factors influence air quality in Aizawl?
2. What are the seasonal patterns in pollutant concentrations?
3. Which weather variables are most predictive of PM2.5/PM10 levels?
4. Can we accurately predict 7-day air quality using historical data?
5. What are the main drivers of air pollution in Aizawl city?

## 🔍 Data Quality Notes

- **Missing Data Handling**: Drop rows with >70% missing data, columns with >50% missing data
- **NASA POWER Data**: Use only in extreme cases for cross-validation
- **Outlier Treatment**: Replace negative values with 0, use median imputation for remaining gaps
- **Temporal Coverage**: 2021-2024 (4 years of daily data)

## 📞 Contact

**Author**: Nishant Kumar  
**Project**: Final AQI Analysis - Aizawl City  
**Institution**: [Your Institution]

---

*This project follows the requirements for the Final AQI Project: Comparative Analysis (2019-2024/25) focusing on Aizawl city's air quality patterns and meteorological relationships.*
