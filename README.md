# 🪐 Exoplanet Mass-Radius Regression

A machine learning project that models the relationship between exoplanet mass and radius using real observational data from NASA's Exoplanet Archive.

The project uses logarithmic transformations and Linear Regression to predict the radius of an exoplanet based on its mass and provides an interactive Streamlit application for visualization and prediction.

---

## Project Overview

Understanding the relationship between a planet's mass and radius is an important problem in planetary science.

This project:

- Retrieves real exoplanet data from NASA's Exoplanet Archive
- Cleans and filters planetary observations
- Applies logarithmic transformations to handle non-linear scaling
- Trains a Linear Regression model
- Evaluates model performance using R² and RMSE
- Provides an interactive Streamlit application for predictions

---

## Dataset

**Source:** NASA Exoplanet Archive

The dataset contains confirmed exoplanets with measurements for:

- Planet Mass (Jupiter Masses)
- Planet Radius (Jupiter Radii)

After preprocessing, invalid and missing observations are removed before training the model.

---

## Methodology

### 1. Data Collection

Data is retrieved directly from NASA's Exoplanet Archive API.

### 2. Data Cleaning

The dataset is filtered to:

- Keep only default planetary measurements
- Remove missing values
- Remove invalid mass and radius values
- Exclude extreme outliers

### 3. Feature Engineering

Mass and radius are transformed using:

```math
\log_{10}(Mass)
```

and

```math
\log_{10}(Radius)
```

This converts the non-linear mass-radius relationship into a form that can be modeled using Linear Regression.

### 4. Model Training

A Linear Regression model is trained on the transformed data using an 80/20 train-test split.

### 5. Evaluation

Performance is measured using:

- R² Score
- Root Mean Squared Error (RMSE)

---

## Results

Example model output:

- R² ≈ 0.75
- RMSE ≈ 0.20

The model successfully captures the overall mass-radius relationship observed in exoplanet data.

---

## Interactive Application

The Streamlit application allows users to:

- View model performance metrics
- Visualize the mass-radius relationship
- Explore regression plots
- Predict the radius of an exoplanet from its mass

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Requests
- Streamlit

---

## Screenshots

### Regression Results

![Regression Plot](screenshots/regression_plot.png)

### Streamlit Application

![Streamlit App](screenshots/app.png)

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/exoplanet-mass-radius-predictor.git
cd exoplanet-mass-radius-predictor
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment:

### Windows

```bash
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run exoplanet-mass-radius.py
```

---

## Notes

This project was originally developed as part of a university group project and is presented here for educational and portfolio purposes.

---

## Future Improvements

- Explore non-linear regression models
- Compare multiple machine learning algorithms
- Add confidence intervals to predictions
- Investigate additional planetary features beyond mass