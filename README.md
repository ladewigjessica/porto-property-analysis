# Porto Property Market Analysis 🏠

Manual data collection meets exploratory analysis. Built as a course assignment at CINEL, expanded afterwards.

I collected 98 listings from three Portuguese property sites (Idealista, Imovirtual, and 100Domus) in October 2025 — two central Porto parishes, Cedofeita and Bonfim. The question was simple: does location drive price, or is it mostly about size?

## What it does

- Loads and cleans the dataset (missing values, outlier flagging, feature engineering)
- Exploratory analysis with price breakdowns by parish, property type, and size category
- Correlation analysis — what actually predicts price
- Two regression models: simple linear (area only) and multiple linear (area, bedrooms, year built)
- Model comparison with R² and MAE

## Results

Area is the dominant predictor (r = 0.81). Parish matters less than expected — Cedofeita has a higher median price per m² (5,567 € vs 4,591 €), but the distributions overlap considerably. Adding bedrooms and year of construction to the model did not improve prediction, likely because both variables correlate with area or carry little signal in a dataset this size.

Simple model (area only): R² = 0.41  
Multiple model (area + bedrooms + year built): R² = 0.40

## Tools

Python · pandas · scikit-learn · Matplotlib · Seaborn

## Data

Collected manually in October 2025. Each listing includes parish, price, area, number of bedrooms, property type, year of construction, and available amenities (balcony, garage, garden, etc.). Dataset is included in the repository.
