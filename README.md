# Melbourne-Housing-Price-Prediction-Using-Decision-Tree-Regression
1. Introduction
Property valuation is an important aspect of the real estate industry. House prices are influenced by several factors such as location, land size, number of rooms, bathrooms, and other property characteristics. Machine learning provides a data-driven approach to analyzing these factors and predicting housing prices.
This project uses the Melbourne Housing Dataset to prepare housing data and develop a Decision Tree Regression model capable of predicting property prices. The project covers data exploration, cleaning, feature selection, and model training using Python and Scikit-learn.

2. Project Objectives
The objectives of this project are:
Load and explore the Melbourne Housing Dataset.
Analyze the structure and quality of the data.
Clean the dataset by removing missing values.
Select relevant features for price prediction.
Define the target variable.
Create a feature matrix for machine learning.
Train a Decision Tree Regression model.
Prepare the model for future prediction and evaluation.

3. Dataset Description
The Melbourne Housing Dataset contains information about residential properties in Melbourne, Australia.
Dataset Information
Total Records: 13,580
Total Features: 21 Columns
Target Variable: Price
Key Features
Rooms
Bathroom
Landsize
Latitude
Longitude
BuildingArea
YearBuilt
Distance
Propertycount
<img width="1410" height="412" alt="image" src="https://github.com/user-attachments/assets/d3adf5e8-27be-4e87-af99-4020fa37111b" />


5. Tools and Libraries Used
Programming Language
Python
Libraries
import pandas as pd
from sklearn.tree import DecisionTreeRegressor
Development Environment
Jupyter Notebook

6. Data Import and Loading
The dataset was imported into Python using the Pandas library.
df = pd.read_csv("melb_data.csv")
The dataset was successfully loaded into a DataFrame for analysis.
<img width="1410" height="412" alt="image" src="https://github.com/user-attachments/assets/5ce4bbd0-a291-4554-a9e1-6663b77ca554" />


8. Data Exploration
The dataset was explored to understand its structure and contents.
df
The dataset consists of both numerical and categorical variables related to housing characteristics and sales information.

9. Statistical Summary
Descriptive statistics were generated using:
df.describe()
<img width="1162" height="220" alt="image" src="https://github.com/user-attachments/assets/f7f66b5c-ce90-4651-9b9c-0036db1b3791" />

Key Results
Variable
Mean
Rooms
2.94
Price
1,075,684
Bathroom
1.53
Car
1.61
Landsize
558.42

The analysis revealed significant variation in property characteristics and prices.

8. Data Cleaning
Missing values were removed from the dataset.
df = df.dropna(axis=0)
This ensured that only complete records were used during model development.
<img width="1107" height="240" alt="image" src="https://github.com/user-attachments/assets/9df56aba-9130-4cd5-938c-da2bd5d1c1a8" />


10. Target Variable Selection
The target variable was defined as:
y = df["Price"]
Price represents the value the model aims to predict.
11. Feature Selection
The following predictor variables were selected:
df_features = [
    "Rooms",
    "Bathroom",
    "Latitude",
    "Longitude",
    "Landsize"
]
These features were chosen because they are likely to influence housing prices.

12. Creating the Feature Matrix
The selected features were stored in a feature matrix.
X = df[df_features]
The feature matrix contained:
13,580 observations
5 predictor variables
<img width="777" height="727" alt="image" src="https://github.com/user-attachments/assets/5d02670e-25ab-4a56-9763-005771c4397c" />


14. Data Validation
The dataset was validated using:
X.head()
X.head(15)
X.describe()
This confirmed that the selected variables were correctly extracted and suitable for machine learning.
<img width="635" height="252" alt="image" src="https://github.com/user-attachments/assets/5ca28b3e-fcde-44c6-868d-f51ad4f47794" />


16. Model Selection
A Decision Tree Regressor was selected for price prediction.
from sklearn.tree import DecisionTreeRegressor
The algorithm was chosen because it can identify patterns and relationships within the housing dataset.

17. Model Creation
The model was initialized using:
melbourne_model = DecisionTreeRegressor(random_state=1)
The fixed random state ensures reproducible results.


18. Model Training
The model was trained using:
melbourne_model.fit(X, y)
The training process allowed the model to learn relationships between property characteristics and housing prices.
19. Results
The model was successfully trained and returned:
DecisionTreeRegressor(random_state=1)
This indicates that the training process completed successfully.
<img width="812" height="290" alt="image" src="https://github.com/user-attachments/assets/7f1f792f-b8af-4ba1-b66a-20384d669e27" />

21. Conclusion
This project successfully applied data analytics and machine learning techniques to a real-world housing dataset. The dataset was explored, cleaned, and prepared for analysis. Relevant housing features were selected and used to train a Decision Tree Regression model capable of learning patterns associated with property prices.
The trained model provides a foundation for future prediction and evaluation tasks and demonstrates the practical application of machine learning in the real estate industry.

