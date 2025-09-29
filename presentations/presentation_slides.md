# Final AQI Project Presentation: Aizawl City Air Quality Analysis (2021-2024)

**Author**: Nishant Kumar  
**Duration**: 7 minutes + 3 minutes Q&A  
**Total Slides**: 10

---

## Slide 1: Title Slide
**Final AQI Project: Aizawl City Air Quality Analysis (2021-2024)**

*Quantitative Analysis of Air Quality and Meteorological Drivers*

**Author**: Nishant Kumar  
**Data Source**: CPCB NAMP/AQI Bulletin Archive  
**Analysis Period**: 2021-2024  
**City**: Aizawl, Mizoram, India

---

## Slide 2: Project Objectives
**Research Objectives**

🎯 **Primary Goal**: Quantitatively understand air quality-weather relationships in Aizawl

📊 **Key Questions**:
- How do meteorological factors influence pollution levels?
- What are the seasonal patterns in air quality?
- Can we predict 7-day PM2.5/PM10 concentrations?

🔬 **Methodology**: Statistical analysis + Machine Learning (ANN)

---

## Slide 3: Dataset Overview
**Data Characteristics**

📅 **Temporal Coverage**: 1,461 daily records (2021-2024)

🌬️ **Air Quality Parameters**:
- PM2.5, PM10, NO2, SO2, CO, Ozone

🌡️ **Meteorological Variables**:
- Humidity, Wind Speed/Direction, Solar Radiation, Pressure, Rainfall

✅ **Data Quality**: Cleaned dataset with <1% missing values

---

## Slide 4: Key Findings - Correlations
**Meteorological Influence on Air Quality**

**PM2.5 Correlations**:
- 🔴 **Humidity**: -0.501 (strong negative) - Higher RH reduces PM2.5
- 🔴 **Wind Speed**: -0.162 (moderate negative) - Wind disperses particles
- 🟡 **Solar Radiation**: 0.011 (weak positive) - Minimal correlation

**PM10 Correlations**:
- 🔴 **Humidity**: -0.475 (strong negative) - Humidity reduces PM10
- 🔴 **Wind Speed**: -0.179 (moderate negative) - Wind disperses coarse particles
- 🟢 **Solar Radiation**: 0.312 (moderate positive) - Dust correlation

---

## Slide 5: Seasonal Patterns
**Air Quality Trends by Season**

❄️ **Winter (Dec-Feb)**: 
- Highest pollution levels
- Temperature inversions trap pollutants

🌧️ **Monsoon (Jun-Sep)**:
- Lowest pollution levels
- Rainfall and high humidity clean the air

☀️ **Summer (Mar-May)**:
- Moderate levels
- Dust storms contribute to PM10

🍂 **Post-Monsoon (Oct-Nov)**:
- Gradual increase as humidity decreases

---

## Slide 6: Regression Analysis Results
**Statistical Model Performance**

**PM2.5 Model**:
- 📊 R² = 0.272 (27.2% variance explained)
- 📏 RMSE = 11.76 µg/m³
- 🔑 Key predictors: Humidity (-0.328), Wind Speed (0.317)

**PM10 Model**:
- 📊 R² = 0.310 (31.0% variance explained)
- 📏 RMSE = 26.84 µg/m³
- 🔑 Key predictors: Humidity (-0.745), Wind Speed (1.859)

**Interpretation**: Meteorological factors explain ~30% of pollution variance

---

## Slide 7: ANN Prediction Model
**7-Day Air Quality Forecasting**

**PM2.5 Prediction**:
- 🎯 Training R² = 0.972, Testing R² = 0.790
- 📏 RMSE = 6.23 µg/m³ (testing)
- ✅ Excellent predictive capability

**PM10 Prediction**:
- 🎯 Training R² = 0.938, Testing R² = 0.769
- 📏 RMSE = 15.16 µg/m³ (testing)
- ✅ Good predictive performance

**Model Features**: Lagged variables + meteorological data

---

## Slide 8: Key Insights
**Research Insights**

🌬️ **Primary Drivers**:
- Humidity is the strongest meteorological predictor
- Wind speed provides dispersion effects
- Solar radiation shows mixed correlations

📈 **Seasonal Dynamics**:
- Clear winter pollution peaks
- Monsoon cleaning effects
- Dust contribution during summer

🤖 **Predictive Capability**:
- ANN models achieve 77-79% accuracy
- 7-day forecasting is feasible
- Temporal patterns are well-captured

---

## Slide 9: Policy Implications
**Recommendations for Air Quality Management**

🏛️ **Policy Applications**:
- Humidity-based pollution control strategies
- Wind pattern analysis for dispersion modeling
- Seasonal air quality management plans

🔮 **Future Applications**:
- Early warning systems for high pollution days
- Real-time air quality forecasting
- Public health protection measures

📊 **Data-Driven Decisions**:
- Evidence-based policy formulation
- Resource allocation optimization
- Environmental monitoring enhancement

---

## Slide 10: Conclusion & Future Work
**Project Summary**

✅ **Achievements**:
- Quantified weather-air quality relationships
- Identified seasonal pollution patterns
- Developed reliable prediction models

🔬 **Limitations**:
- 4-year dataset limitation
- Single monitoring station
- No emission source data

🚀 **Future Directions**:
- Extended temporal and spatial coverage
- Integration of emission inventories
- Advanced deep learning models
- Real-time operational forecasting

**Thank you for your attention!**

---

## Q&A Session (3 minutes)

**Expected Questions**:
1. How does this compare to other Indian cities?
2. What about the impact of local emissions?
3. How can this model be operationalized?
4. What are the health implications of these findings?
5. How reliable are the 7-day predictions?

**Key Points for Answers**:
- Emphasize the strong correlation findings
- Discuss the practical applications
- Highlight the model's predictive performance
- Mention the need for continuous monitoring
