# House Price Prediction Using Linear Regression

A Machine Learning project that predicts house prices based on property area using **Simple Linear Regression** with Python and Scikit-learn.

## Project Overview

House prices depend on several factors, including location, size, and property features. This project demonstrates how Machine Learning can be used to predict house prices based on the area of a property.

The project uses Simple Linear Regression to understand the relationship between house area and price.

## Objectives

- Understand the relationship between house area and price.
- Explore and visualize the dataset.
- Build a Linear Regression model.
- Split the dataset into training and testing sets.
- Predict house prices using the trained model.
- Evaluate model performance.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Visual Studio Code

## Machine Learning Algorithm

**Simple Linear Regression**

Linear Regression is a supervised Machine Learning algorithm used to predict a continuous numerical value based on one independent variable.

In this project:

- **Independent Variable (X):** Area
- **Dependent Variable (Y):** Price

## Project Structure

```text
House-Price-Prediction/
│
├── house_price.py
├── README.md
└── Housing.csv
```

*Note: `Housing.csv` is needed if your Python script loads the dataset locally.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/aimanzuha123/House-Price-Prediction-Using-Linear-Regression.git
```

### 2. Navigate to the Project Folder

```bash
cd House-Price-Prediction-Using-Linear-Regression
```

### 3. Install Required Libraries

```bash
pip install numpy pandas matplotlib scikit-learn
```

### 4. Run the Python Program

```bash
python house_price.py
```

## Project Workflow

1. Import the required Python libraries.
2. Load the housing dataset.
3. Explore and understand the dataset.
4. Select the area and price columns.
5. Visualize the relationship using a scatter plot.
6. Split the dataset into training and testing data.
7. Train the Linear Regression model.
8. Predict house prices.
9. Evaluate the model performance.

## Evaluation Metrics

The following metrics can be used to evaluate the model:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R-squared Score (R²)

## Expected Output

The project generates a scatter plot showing the relationship between house area and price. After training, the Linear Regression model can be used to predict house prices based on property area.

## Future Improvements

- Include additional features such as bedrooms and location.
- Improve prediction accuracy.
- Compare different regression algorithms.
- Develop a simple web application for house price prediction.

## Author

**Aiman Zuha**

GitHub: [@aimanzuha123](https://github.com/aimanzuha123)

---

⭐ If you find this project useful, consider giving the repository a star!
