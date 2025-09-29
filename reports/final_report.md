# Final AQI Project Report: Aizawl City Air Quality Analysis (2021-2024)

**Author**: Nishant Kumar  
**Date**: December 2024  
**Project**: Comparative Analysis of Air Quality and Meteorological Drivers

## 1. Executive Summary

This study quantitatively analyzed the relationship between air quality parameters and meteorological drivers in Aizawl city from 2021-2024. Using CPCB data, we examined 1,461 daily records covering six major pollutants and six meteorological variables. Key findings reveal significant correlations between weather patterns and air quality, with humidity and wind speed being primary drivers of pollution levels.

## 2. Objectives

1. **Primary Objective**: Quantitatively understand the relationship between air quality (AQI & pollutant concentrations) and meteorological drivers in Aizawl city
2. **Secondary Objectives**: 
   - Test hypotheses about weather influence on pollution levels
   - Identify seasonal patterns and peak periods
   - Develop predictive models for 7-day PM2.5 and PM10 concentrations

## 3. Methodology

### 3.1 Data Source and Preprocessing
- **Data Source**: CPCB NAMP/AQI Bulletin Archive (2021-2024)
- **Total Records**: 1,461 daily observations
- **Data Cleaning**: Removed columns with >50% missing data, rows with >70% missing data
- **Missing Value Treatment**: Forward fill followed by median imputation

### 3.2 Variables Analyzed
**Air Quality Parameters**:
- PM2.5 (µg/m³), PM10 (µg/m³), NO2 (µg/m³), SO2 (µg/m³), CO (mg/m³), Ozone (µg/m³)

**Meteorological Parameters**:
- RH (%) - Relative Humidity, WS (m/s) - Wind Speed, WD (deg) - Wind Direction
- SR (W/m²) - Solar Radiation, BP (mmHg) - Barometric Pressure, TOT-RF (mm) - Total Rainfall

### 3.3 Analytical Methods
1. **Exploratory Data Analysis**: Time series analysis, seasonal decomposition
2. **Statistical Analysis**: Pearson and Spearman correlation analysis
3. **Regression Modeling**: Linear regression for pollutant-weather relationships
4. **Machine Learning**: Artificial Neural Network (ANN) for 7-day prediction

## 4. Key Findings

### 4.1 Correlation Analysis

**PM2.5 Correlations**:
- **Strong Negative**: RH (-0.501, p<0.001) - Higher humidity reduces PM2.5
- **Moderate Negative**: WS (-0.162, p<0.001) - Higher wind speed disperses particles
- **Weak Positive**: SR (0.011, p=0.682) - Solar radiation shows minimal correlation

**PM10 Correlations**:
- **Strong Negative**: RH (-0.475, p<0.001) - Humidity significantly reduces PM10
- **Moderate Negative**: WS (-0.179, p<0.001) - Wind speed helps disperse coarse particles
- **Moderate Positive**: SR (0.312, p<0.001) - Solar radiation correlates with PM10

### 4.2 Regression Analysis

**PM2.5 Model Performance**:
- R² = 0.272 (27.2% variance explained)
- RMSE = 11.76 µg/m³
- Key predictors: RH (-0.328), WS (0.317)

**PM10 Model Performance**:
- R² = 0.310 (31.0% variance explained)
- RMSE = 26.84 µg/m³
- Key predictors: RH (-0.745), WS (1.859)

### 4.3 Seasonal Patterns

- **Winter (Dec-Feb)**: Highest pollution levels due to temperature inversions
- **Monsoon (Jun-Sep)**: Lowest pollution due to rainfall and high humidity
- **Summer (Mar-May)**: Moderate levels with dust storms contributing to PM10
- **Post-Monsoon (Oct-Nov)**: Gradual increase as humidity decreases

### 4.4 ANN Prediction Model

**PM2.5 Prediction**:
- Training R² = 0.972, Testing R² = 0.790
- RMSE = 6.23 µg/m³ (testing)
- Model effectively captures temporal patterns

**PM10 Prediction**:
- Training R² = 0.938, Testing R² = 0.769
- RMSE = 15.16 µg/m³ (testing)
- Good predictive capability for coarse particles

## 5. Discussion

### 5.1 Meteorological Influence
The analysis confirms that meteorological factors significantly influence air quality in Aizawl:
- **Humidity** is the strongest predictor, with higher RH reducing both PM2.5 and PM10
- **Wind Speed** shows negative correlation, indicating dispersion effects
- **Solar Radiation** has mixed effects, positive for PM10 but minimal for PM2.5

### 5.2 Seasonal Variations
Clear seasonal patterns emerge:
- **Winter pollution peaks** align with temperature inversions and low wind speeds
- **Monsoon cleaning effect** is evident through high humidity and rainfall
- **Dust contribution** to PM10 during summer months

### 5.3 Predictive Capability
The ANN models demonstrate strong predictive performance:
- **High training accuracy** indicates good model fit
- **Reasonable testing performance** suggests generalizability
- **7-day prediction capability** enables early warning systems

## 6. Limitations

1. **Data Quality**: Some meteorological variables had significant missing data
2. **Temporal Scope**: Limited to 4 years (2021-2024)
3. **Spatial Resolution**: Single monitoring station data
4. **External Factors**: No consideration of emission sources or policy changes
5. **Model Complexity**: ANN model may overfit to training data

## 7. Recommendations

### 7.1 Policy Implications
1. **Humidity Management**: Consider humidity-based pollution control strategies
2. **Wind Pattern Analysis**: Develop wind-based dispersion models
3. **Seasonal Planning**: Implement seasonal air quality management plans

### 7.2 Future Research
1. **Extended Dataset**: Include more years and additional monitoring stations
2. **Emission Sources**: Incorporate local emission inventory data
3. **Advanced Models**: Explore LSTM and other deep learning approaches
4. **Real-time Prediction**: Develop operational forecasting system

## 8. Conclusion

This study successfully quantified the relationship between meteorological drivers and air quality in Aizawl city. The findings demonstrate that humidity and wind speed are primary meteorological drivers of pollution levels, with clear seasonal patterns evident. The developed ANN models provide reliable 7-day predictions for PM2.5 and PM10 concentrations, supporting air quality management and public health protection efforts.

The analysis contributes to understanding air quality dynamics in northeastern Indian cities and provides a foundation for developing predictive air quality management systems.

---

**Word Count**: 1,247 words  
**References**: CPCB NAMP/AQI Bulletin Archive, Statistical Analysis Methods, Machine Learning Applications in Air Quality
