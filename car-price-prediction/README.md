# Car Price Prediction Using Machine Learning

A Machine Learning project that predicts car prices based on vehicle specifications and characteristics. The project covers the complete workflow, starting with data exploration and preprocessing, followed by feature selection and regression model development, and ending with deployment through a Flask web application.

## Project Overview

The objective of this project is to build a regression model capable of estimating car prices using different vehicle attributes.

The workflow includes:

- Exploring and understanding the dataset.
- Cleaning and preprocessing the data.
- Performing Exploratory Data Analysis (EDA).
- Identifying relationships between vehicle features and car prices.
- Selecting relevant features using Recursive Feature Elimination (RFE).
- Training and evaluating multiple regression models.
- Deploying the selected model using Flask.

## Project Workflow

### 1. Data Cleaning & Preprocessing

- Loaded and inspected the car price dataset.
- Removed irrelevant columns such as `car_ID`.
- Extracted car manufacturers from vehicle names.
- Standardized inconsistent manufacturer names.
- Identified numerical and categorical features.
- Prepared the dataset for machine learning.

### 2. Exploratory Data Analysis (EDA)

Used statistical analysis and data visualization to understand the dataset and identify patterns affecting car prices.

Key analysis areas:

- Car manufacturer distribution.
- Fuel type and aspiration analysis.
- Price distribution across vehicle categories.
- Relationships between numerical features and car prices.
- Correlation analysis to understand feature relationships.
- Visualization using distribution plots, scatter plots, box plots, pair plots, and correlation heatmaps.

### 3. Feature Selection

Applied **Recursive Feature Elimination (RFE)** with a Random Forest Regressor to identify the most relevant predictive features.

The selected features include:

- Car body
- Wheelbase
- Car length, width, and height
- Curb weight
- Engine size
- Fuel system
- Bore ratio and stroke
- Compression ratio
- Horsepower
- Peak RPM
- City MPG
- Highway MPG

### 4. Model Training & Evaluation

Trained and compared three regression algorithms:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

The models were evaluated using the R² score on a held-out test dataset.

#### Model Performance

| Model | R² Score |
|---|---:|
| Linear Regression | 73.75% |
| Decision Tree Regressor | 85.39% |
| Random Forest Regressor | **91.30%** |

**Best Performing Model:** Random Forest Regressor

The Random Forest model achieved an R² score of approximately 91.3%, making it the best-performing model among the three tested algorithms.

### 5. Model Deployment

- Saved the trained Random Forest model using Joblib.
- Developed a web application using Flask.
- Created an input interface for vehicle specifications.
- Integrated the trained model to generate car price predictions.
- Displayed the predicted price through a results page.

## Technologies & Tools

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Feature Selection:** Recursive Feature Elimination (RFE)
- **Model Persistence:** Joblib
- **Web Framework:** Flask

## Project Structure

```text
predict_car_prices/
│
├── model/
│   ├── traning_Car.ipynb
│   └── car_model.pkl
│
├── static/
│
├── templates/
│   ├── index.html
│   └── result.html
│
├── app.py
├── requirements.txt
├── Procfile
├── runtime.txt
└── README.md
```

## Run Locally

1. Clone the repository:

```bash
git clone https://github.com/marwa7mdi/predict_car_prices.git
```

2. Navigate to the project directory:

```bash
cd predict_car_prices
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Run the Flask application:

```bash
python app.py
```

5. Open the application in your browser:

```text
http://127.0.0.1:5000/
```

## Project Resources

- **GitHub Repository:** [Car Price Prediction](https://github.com/marwa7mdi/predict_car_prices)
- **Model Training Notebook:** [View Jupyter Notebook](https://github.com/marwa7mdi/predict_car_prices/blob/master/model/traning_Car.ipynb)
- **Web Application:** [Try the Car Price Prediction App](https://eg-predict-car-price.herokuapp.com/)

---

*This project demonstrates an end-to-end Machine Learning workflow, from data exploration and predictive modeling to deploying a model as a web application.*
