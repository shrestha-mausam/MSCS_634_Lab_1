# Weather Data Visualization, Preprocessing and Statistical Analysis

## Purpose

This lab work demonstrates comprehensive data analysis techniques including:

- **Data Collection**: Loading and exploring weather data from Kaggle containing 1 million observations across multiple locations
- **Data Visualization**: Creating meaningful visualizations to explore relationships and patterns in weather data
- **Data Preprocessing**: Implementing various preprocessing techniques including missing value handling, outlier detection and removal, data reduction, scaling, and discretization
- **Statistical Analysis**: Performing comprehensive statistical analysis including central tendency measures, dispersion measures, and correlation analysis

The dataset contains weather observations from various US cities including San Diego, Philadelphia, San Antonio, Los Angeles, Chicago, and others, with features such as temperature, humidity, precipitation, and wind speed.

## Key Insights

### Visualization Insights

#### 1. Line Plot: Temperature Trends Over Time
- **Key Finding**: Temperature trends show seasonal patterns and significant variations between different geographic locations
- **Insight**: Cities in different climate zones (e.g., San Diego vs. Philadelphia) exhibit distinct temperature profiles, with northern cities showing more extreme seasonal variations while southern cities maintain more moderate ranges

#### 2. Pie Chart: Proportion of Observations by Location
- **Key Finding**: The distribution of observations across locations helps identify potential data collection imbalances
- **Insight**: Understanding the proportion of data from each location is crucial for ensuring representative analysis and avoiding location-based biases in statistical measures

### Statistical Analysis Insights

#### Central Tendency Measures
- The mean temperature across all locations provides a baseline for understanding typical weather conditions
- Median values help identify the central tendency while being resistant to outliers
- Mode analysis reveals the most frequently occurring weather conditions

#### Dispersion Measures
- **Range**: Significant temperature ranges indicate diverse climatic conditions across locations
- **IQR (Interquartile Range)**: Helps identify the spread of the middle 50% of data, useful for outlier detection
- **Standard Deviation**: Quantifies the variability in weather parameters, showing how much values deviate from the mean

#### Correlation Analysis
- Correlation matrix reveals relationships between numerical weather variables (temperature, humidity, precipitation, wind speed)
- Understanding these correlations helps in feature selection and predicting weather patterns
- For example, temperature and humidity may show negative correlation in certain locations due to climatic factors

## Challenges Faced and Decisions Made

### Challenges

1. **Missing Values**: The original dataset had no missing values, so we introduced a small percentage (2%) for demonstration purposes to showcase various imputation techniques
   - **Decision**: Used multiple techniques (forward fill, backward fill, mean/median replacement) to demonstrate different approaches

2. **Outlier Detection**: With a large dataset (1 million rows), outlier detection using IQR method identified minimal outliers
   - **Decision**: Used IQR method with 1.5*IQR rule, which is a standard statistical approach for outlier identification

3. **Data Size**: Processing 1 million rows for visualization and analysis required computational resources
   - **Decision**: Implemented data reduction techniques (sampling by number and percentage) to create manageable subsets while preserving data characteristics

4. **Scaling Requirements**: Different numerical features had vastly different scales (temperature in °C vs. humidity in percentage)
   - **Decision**: Implemented both Min-Max scaling and Z-score standardization to demonstrate different normalization approaches

### Decisions Made

1. **Visualization Selection**: Chose line plot for temporal trends and pie chart for categorical distribution to provide complementary insights
2. **Preprocessing Pipeline**: Maintained a clear sequence of preprocessing steps (missing values → outliers → reduction → scaling/discretization) to show logical data preparation workflow
3. **Statistical Analysis Dataset**: Used the processed dataset (after outlier removal) but before data reduction to ensure statistical measures reflect the full dataset characteristics
4. **Discretization Bins**: Created meaningful temperature categories (Very Cold, Cold, Mild, Warm, Hot) and humidity categories (Low, Medium, High) based on typical weather interpretation standards

## How to Run

### Prerequisites

- Python 3.8 or higher
- Virtual environment (venv)
- VS Code with Jupyter extension

### Setup Instructions

1. **Activate Virtual Environment**

   ```bash
   # Navigate to the project directory
   cd /Users/mshrestha/Projects/ucumberlands/mscs-634/MSCS_634_Lab_1

   # Activate virtual environment
   source venv/bin/activate  # On macOS/Linux
   # OR
   venv\Scripts\activate  # On Windows
   ```

2. **Install Dependencies**

   ```bash
   pip install -r requirements.txt
   ```

   This will install all required packages including:
   - Jupyter and JupyterLab
   - pandas for data manipulation
   - seaborn and matplotlib for visualization
   - numpy for numerical operations
   - kagglehub for dataset download
   - scikit-learn for preprocessing

3. **Using Jupyter Extension in VS Code**

   - Open VS Code
   - Install the "Jupyter" extension from the VS Code marketplace if not already installed
   - Open the `notebook.ipynb` file
   - VS Code will automatically detect the Jupyter notebook
   - Select the Python interpreter from your virtual environment:
     - Press `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows/Linux)
     - Type "Python: Select Interpreter"
     - Choose the interpreter from your `venv` folder (e.g., `./venv/bin/python`)

4. **Run the Notebook**

   - Click "Run All" in the notebook toolbar, OR
   - Run cells individually by clicking the "Run Cell" button or pressing `Shift+Enter`
   - The notebook will:
     - Download the weather dataset from Kaggle (requires internet connection)
     - Load and display the first 5 rows
     - Create visualizations (line plot and pie chart)
     - Perform data preprocessing steps
     - Execute statistical analysis

### Running from Command Line (Alternative)

If you prefer using Jupyter from the command line:

```bash
# Ensure venv is activated
source venv/bin/activate

# Launch Jupyter Notebook
jupyter notebook

# OR launch JupyterLab
jupyter lab
```

Then open `notebook.ipynb` from the Jupyter interface.

### Notes

- The dataset will be downloaded automatically on first run using `kagglehub`
- Some cells may take a few minutes to execute due to the dataset size (1 million rows)
- Ensure you have sufficient memory for processing large datasets
- All visualizations will be displayed inline in the notebook
- Screenshots can be taken directly from the notebook outputs for documentation

## File Structure

```
MSCS_634_Lab_1/
├── notebook.ipynb          # Main Jupyter notebook with all analysis
├── requirements.txt         # Python package dependencies
├── README.md               # This file
├── venv/                   # Virtual environment (not tracked in git)
└── screenshots/            # Screenshots of outputs (created during execution)
```

## Author

**Mausam Shrestha**  
Course: MSCS-634 Advanced Big Data And Data Mining  
Date: November 2nd, 2025  
Assignment: Lab 1

