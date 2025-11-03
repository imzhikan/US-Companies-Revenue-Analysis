# U.S. Companies Revenue Analysis

This project performs a comprehensive analysis of the largest companies in the United States by revenue, including exploratory data analysis (EDA), statistical testing, and machine learning models for classification and regression.

## Project Overview

The project scrapes data from Wikipedia about the largest U.S. companies by revenue and performs various analyses to understand:
- Revenue distribution and growth patterns across industries
- Relationships between company size, employees, and revenue
- Geographic distribution of company headquarters
- Predictive modeling for revenue growth
- Classification of companies by growth categories

## Dataset

The dataset is scraped from [Wikipedia's List of Largest Companies in the United States by Revenue](https://en.wikipedia.org/wiki/List_of_largest_companies_in_the_United_States_by_revenue) and includes:
- Company name
- Revenue (USD millions)
- Number of employees
- Revenue growth (%)
- Industry
- Headquarters location

## Project Structure

```
├── builddataframe.ipynb              # Data scraping from Wikipedia
├── EDAcompaniesandvisualization.ipynb # Exploratory Data Analysis and visualizations
├── classifiercompanies.ipynb         # Classification model for growth categories
├── regressioncompanies.ipynb         # Regression model for revenue growth prediction
├── normalitytest1.ipynb              # Normality tests using Q-Q plots
├── normalitytest2.ipynb              # Additional normality analysis
├── experiment1.ipynb                 # Mann-Whitney U test for industry comparison
├── experiment2.ipynb                 # Additional statistical experiments
├── largest_companies_by_revenue.csv  # Scraped dataset
├── requirements.txt                  # Python dependencies
└── README.md                         # Project documentation
```

## Key Features

### 1. Data Collection (`builddataframe.ipynb`)
- Web scraping using Selenium and BeautifulSoup
- Automated data extraction from Wikipedia
- Data cleaning and CSV export

### 2. Exploratory Data Analysis (`EDAcompaniesandvisualization.ipynb`)
- Revenue growth distribution analysis
- Industry-wise revenue and growth comparison
- Employee count analysis
- Geographic distribution of headquarters
- Correlation analysis between variables
- Market share analysis by industry
- Identification of high-growth and negative-growth companies

### 3. Classification Model (`classifiercompanies.ipynb`)
- Gradient Boosting Classifier
- Categorizes companies into growth categories (Low, Medium, High)
- One-hot encoding for categorical features (Industry, Headquarters)
- Model evaluation using classification report

### 4. Regression Model (`regressioncompanies.ipynb`)
- Gradient Boosting Regressor for revenue growth prediction
- Hyperparameter tuning using GridSearchCV
- Feature engineering with categorical encoding
- Model evaluation using MSE and MAE
- Prediction capabilities for new company data

### 5. Statistical Testing
- **Normality Tests** (`normalitytest1.ipynb`, `normalitytest2.ipynb`): Q-Q plots and histogram analysis
- **Mann-Whitney U Test** (`experiment1.ipynb`): Comparing Tech/Finance industries vs. other industries

## Installation

1. Clone this repository
2. Install required packages:

```bash
pip install -r requirements.txt
```

3. Ensure you have Chrome browser installed for web scraping

## Usage

### 1. Data Collection
Run `builddataframe.ipynb` to scrape fresh data from Wikipedia:
```python
# The notebook will automatically:
# - Launch Chrome browser
# - Scrape the Wikipedia page
# - Save data to 'largest_companies_by_revenue.csv'
```

### 2. Exploratory Data Analysis
Open `EDAcompaniesandvisualization.ipynb` to:
- Visualize revenue and growth distributions
- Analyze industry trends
- Explore geographic patterns
- Generate correlation heatmaps

### 3. Machine Learning Models

**Classification:**
```python
# Run classifiercompanies.ipynb to:
# - Train a growth category classifier
# - Evaluate model performance
```

**Regression:**
```python
# Run regressioncompanies.ipynb to:
# - Train a revenue growth predictor
# - Tune hyperparameters
# - Make predictions for new companies
```

### 4. Statistical Analysis
Run the experiment and normality test notebooks to:
- Test data distributions
- Compare industry groups statistically

## Key Findings

- **Industry Insights**: Technology and Financial services show distinct growth patterns
- **Geographic Concentration**: Major economic hubs like New York and San Francisco host the highest-revenue companies
- **Company Size vs. Growth**: Larger companies tend to have stable revenue but lower growth rates
- **Employee-Revenue Correlation**: Strong positive correlation exists between employee count and revenue
- **Growth Variations**: Significant variations in growth rates across different industries

## Model Performance

### Classification Model
- Model: Gradient Boosting Classifier
- Features: Revenue, Employees, Industry, Headquarters
- Target: Growth Category (Low, Medium, High)

### Regression Model
- Model: Gradient Boosting Regressor with GridSearchCV
- Features: Revenue, Employees, Industry, Headquarters
- Target: Revenue Growth (%)
- Metrics: MSE and MAE

## Dependencies

See `requirements.txt` for a complete list of dependencies. Main packages include:
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- selenium
- beautifulsoup4
- scipy

## Future Enhancements

- [ ] Add time-series analysis for year-over-year trends
- [ ] Implement deep learning models for improved predictions
- [ ] Create interactive dashboards using Plotly or Dash
- [ ] Expand dataset to include international companies
- [ ] Add sentiment analysis from company news

## Author

Bahareh Moradi

## License

This project is for educational and research purposes.

## Acknowledgments

- Data source: Wikipedia
- Libraries: scikit-learn, pandas, matplotlib, seaborn, selenium, beautifulsoup4
