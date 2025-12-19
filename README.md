# How to run the code

# Requirements


-Python 3


-Conda or virtual environment support



# Python Libraries


-pandas


-numpy


-matplotlib


-seaborn


# Running the notebook
-In the root folder run cyber_security_analysis.ipynb
-Run all cells from top to bottom to: 

Load the dataset
, 
Clean and preprocess data
, 
Validate data quality
, 
Generate visualizations, 

Perform statistical analysis

# ABOUT THE PROJECT

# Cyber Security Practices Among Users

-The dataset was generated through an online survey designed to collect information on users’ cybersecurity practices,
 awareness, and internet usage behavior. Survey responses were automatically recorded with timestamps and exported 
into an Excel file. No personally identifiable information was collected. The final dataset contains 115 responses and 20 variables.

-To reproduce the analysis, a Python virtual environment was created using Conda and the required libraries (pandas, numpy,
 matplotlib, and seaborn) were installed. The analysis was conducted in JupyterLab using a single notebook that contains all 
preprocessing, validation, visualization, and analysis steps. The dataset was loaded directly from the data directory and 
processed sequentially by running the notebook from top to bottom.

-Data preprocessing involved standardizing column names, checking for duplicate records, identifying missing values, and 
resolving inconsistencies in categorical responses. All missing values were handled through logical mapping and standardization,
 resulting in a complete dataset with no missing entries. Categorical variables were encoded into numerical representations 
where required to support analysis.

-Validation was performed using descriptive statistics and distributional analysis. Frequency counts and summary statistics 
were examined before and after preprocessing to confirm data integrity. Visual validation was carried out using bar charts 
and histograms to inspect response distributions and ensure logical consistency across variables.

-All figures and results are generated programmatically, and the analysis is fully reproducible by executing the notebook
 in the specified environment. Metadata describing the dataset source, generation method, parameters, and licensing is 
provided in a separate metadata file to ensure transparency and reproducibility.