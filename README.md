# Turbidity-prediction-model-for-WTP-inlet-raw-water

## 1. Introduction
This project predicts the turbidity of inlet water at the Sundarijal Water Treatment Plant (WTP) using machine learning techniques. Turbidity is a key water quality parameter affecting treatment efficiency and operational planning. Accurate prediction helps optimize chemical dosing, reduce costs, and ensure safe water supply.

This work was completed during my **3-month internship at Kathmandu Upatyaka Khanepani Limited (KUKL)**. I personally developed the code, performed data preprocessing, built machine learning models, and conducted the analysis.

## 2. Objective
Develop a regression-based machine learning model to accurately predict incoming turbidity using historical water quality parameters from the Melamchi River.

## 3. Dataset
- **Source:** Melamchi River data used by KUKL(Due to confidentiality the dataset is not shared here)  
- **Duration:** One Nepali fiscal year (Baisakh – Chaitra 2081)  
- **Target:** Turbidity (NTU)  
- **Features:**  
  - Appearance (Clear / Slightly Hazy / Hazy) – Categorical  
  - Color  
  - Temperature  
  - pH  
  - Electrical Conductivity (EC)  

## 4. Data Preprocessing
- Removed missing or inconsistent values  
- Removed top 5% extreme turbidity outliers  
- Log-transformed turbidity (`Log_Turbidity`)  
- Split data: 80% Training, 20% Testing  

## 5. Feature Engineering
- OneHotEncoder for categorical features  
- StandardScaler for numeric features  
- Combined using a scikit-learn Pipeline  

## 6. Machine Learning Models Evaluated
| Model | Type |
|-------|------|
| Linear Regression | Linear |
| Decision Tree Regressor | Tree-based |
| Random Forest Regressor | Ensemble |
| Gradient Boosting Regressor | Ensemble (Boosting)- Best |

## 7. Best Model
- **Gradient Boosting Regressor**  
- R² = 0.815, RMSE = 2.494  
- Strong predictive accuracy for real-world turbidity  

## 8. Visualizations & Interpretation
- **Actual vs Predicted:** Good fit, slight underestimation of extreme values  
- **Feature Importance:** Appearance_Clear most influential  
- **Correlation:** EC negatively correlated; Temperature and Color positively correlated with turbidity  

## 9. Key Insights
- Appearance is the strongest turbidity indicator  
- High EC → clearer water  
- Warm/colored water → higher turbidity  
- ML can support WTP operations effectively  
- Extreme events require additional data (rainfall, sediment)  

## 10. Conclusion
The Gradient Boosting model explained over 81% of turbidity variability, demonstrating practical deployment potential. It slightly underestimates extreme values but accurately captures overall trends, aiding operational planning.

## 11. Future Work
- Include rainfall and upstream sediment data  
- Explore time-series/deep learning models (e.g., LSTM)  
- Integrate real-time data for deployment  


