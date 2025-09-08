# weather-prediction-ml
Weather prediction using machine learning regression models

Weather Prediction using Linear Regression  

 Overview  
This project predicts "temperature" using a "Linear Regression model".  
The dataset is preprocessed, cleaned, and a regression model is trained to estimate weather conditions.  

 Dataset  
- File used: `weatherHistory.csv`  
- Features include: Temperature, Humidity, Wind Speed, Pressure, etc.  
- Dropped irrelevant columns: "Formatted Date, Summary, Daily Summary, Precip Type, Loud Cover"

 Project Workflow  
1. Data Loading & Cleaning
   - Imported dataset using Pandas  
   - Dropped unused/irrelevant columns  
   - Checked missing values and data types  

2. Feature Selection  
   - Independent variables: Selected weather-related features  
   - Target variable: "Temperature (C)" 

3. Model Training
   - Applied "Linear Regression" from `sklearn.linear_model`  
   - Trained model on historical weather data  

4. Evaluation 
   - Measured accuracy using "R² Score"  
   - Visualized predictions vs. actual values  

 Results  
- Model: "Linear Regression" 
- Performance: R² Score ≈ 0.99  

 Tech Stack  
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn
