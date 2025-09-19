# DSN Bootcamp Hackathon 2025 Project 

This project was developed during the **DSN Bootcamp Hackathon 2025**.  
It applies data science and machine learning techniques to predict the prices of used cars based on various features. 

## Project Workflow
Here is the workflow I followed for my project:

1. **Data Setup & Preprocessing**  
   - Imported required Python packages   
   - Handled missing values (discovered that electric cars had missing values in the 'fuel-type' column)
   - Did Feature scaling and engineering   

2. **Exploratory Data Analysis (EDA)**  
   - Visualized key features and distributions   
   - Identified relationships between variables   

3. **Model Development & Hyperparameter Tuning**  
   - Trained ML models on prepared dataset   
   - Applied hyperparameter optimization (using Optuna)   
   - Evaluated model performance using the root mean squared error (RMSE) as the cost function of the model

## Repository Contents
- `DSN_Bootcamp_Hackathon_2025.ipynb` → Main analysis and model training notebook  
- CSV/data files (supporting dataset)  
- `.gitignore` → Keeps junk and large files out of version control  

## Requirements
- Python 3.8+  
- Common libraries: pandas, numpy, matplotlib, seaborn, scikit-learn, optuna, xgboost, catboost

## How to Run
```bash
# Clone repo
git clone https://github.com/ebrain48/DSNBootcampHackathon.git
cd DSNBootcampHackathon 

# Create environment and install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn optuna xgboost catboost
