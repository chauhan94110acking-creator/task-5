# Task 5: Exploratory Data Analysis (EDA)

## Objective
Extract insights using visual and statistical exploration.

## Dataset
Titanic passenger dataset with 891 rows and 12 columns.

## Tools Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Files
- `dataset/titanic.csv` - dataset used for EDA
- `notebooks/task5_titanic_eda.ipynb` - executed Jupyter Notebook
- `reports/titanic_eda_report.pdf` - PDF report of findings
- `visuals/` - charts created during EDA
- `results/` - summary tables in CSV format
- `interview_questions_answers.md` - answers for interview questions
- `requirements.txt` - required Python libraries

## How to Run
1. Install libraries: `pip install -r requirements.txt`
2. Open: `jupyter notebook notebooks/task5_titanic_eda.ipynb`
3. Run all cells from top to bottom.

## Analysis Performed
- `.info()`, `.describe()`, and `.value_counts()`
- Missing-value analysis
- Histogram, boxplot, scatterplot
- Survival comparisons by sex and passenger class
- Correlation heatmap
- Pairplot with compatibility fallback
- Written observations and summary

## Key Findings
- Overall survival rate: 38.38%
- Female passengers had a much higher survival rate than male passengers.
- First-class passengers had the highest survival rate.
- `Cabin` and `Age` contain many missing values.
- Ticket fare is right-skewed and contains outliers.

## Submission
Create a new GitHub repository, upload all project files, and submit the repository link in the internship form.
