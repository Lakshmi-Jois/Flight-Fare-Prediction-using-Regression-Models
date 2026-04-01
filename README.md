# Flight-Fare-Prediction-using-Regression-Models
Machine learning project for predicting airline ticket prices using EDA, preprocessing, and regression models with hyperparameter tuning.

Airline Price Prediction using Machine Learning

 Overview

This project aims to predict airline ticket prices using machine learning techniques. It follows an end-to-end workflow including data preprocessing, exploratory data analysis (EDA), model building, and hyperparameter tuning to achieve accurate and reliable predictions.


Objectives

* Analyze factors affecting airline ticket prices
* Perform data cleaning and preprocessing
* Build and compare multiple regression models
* Optimize model performance using hyperparameter tuning
* Select the best model for production deployment

Dataset & Features

The dataset contains various features influencing flight prices, such as:

* Airline
* Source and Destination
* Date of Journey
* Duration
* Total Stops
* Additional Information


Exploratory Data Analysis (EDA)

* Analyzed data distribution and trends
* Identified relationships between features and price
* Detected outliers and patterns
* Visualized key insights using plots


 Data Preprocessing

* Handling missing values
* Feature engineering (date, time, duration extraction)
* Encoding categorical variables
* Removing low-variance and irrelevant features
* Data transformation and scaling


 Models Implemented

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor
* Gradient Boosting Regressor
* XGBoost Regressor



Model Tuning

* Hyperparameter tuning using:

  * RandomizedSearchCV
  * GridSearchCV
* Both methods converged to similar optimal parameters, indicating model stability


Model Evaluation Metrics

* MAE (Mean Absolute Error)
* RMSE (Root Mean Squared Error)
* MAPE (Mean Absolute Percentage Error)
* R² Score


Results & Insights

* Gradient Boosting showed strong baseline performance
* Tuned Gradient Boosting improved **MAPE**, indicating better relative accuracy
* Random Search and Grid Search produced identical results, confirming consistent optimal parameters
* Slight trade-off observed in RMSE, but overall model performance remained stable



Final Model

The **Tuned Gradient Boosting Model** was selected for deployment due to:

* Improved relative accuracy (lower MAPE)
* Stable and consistent performance
* Robust hyperparameter tuning results

Conclusion

This project demonstrates how machine learning can effectively predict airline ticket prices. By combining EDA, preprocessing, and model tuning, a reliable and production-ready model was developed.


Tech Stack

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* XGBoost


Project Structure

├── data/
├── notebooks/
├── models/
├── README.md


Future Improvements

* Use larger and real-time datasets
* Deploy model using Flask or FastAPI
* Integrate with a web application
* Explore deep learning approaches

