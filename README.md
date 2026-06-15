🎬 Netflix Titles — Data Cleaning with Pandas



A hands-on data cleaning project using the Netflix Titles dataset. Covers the full cleaning pipeline — missing values, 
outlier detection, and text normalization — using Python and pandas.


📁 Repository Structure

├── Project_3_Data_cleaning_with_pandas.ipynb   # Main notebook
├── netflix_titles.csv                           # Dataset (add manually)
└── README.md


📋 Dataset

PropertyDetailFilenetflix_titles.csvSourceKaggle – Netflix Movies and TV ShowsKey columnstype, director, rating, duration, title, date_added


🗂️ Notebook Sections

1. 📊 Dataset Overview


Load data with pd.read_csv()
Inspect data types with .dtypes


2. 🔍 Identifying Missing Data


Count nulls per column: .isnull().sum()
Calculate % of missing values per column


3. 🛠️ Dealing with Missing Data


Drop rows/columns: .drop(), .dropna(), boolean indexing with ~
Fill values: .fillna() using mode, fixed value, .bfill() / .ffill()
Extract structured data from strings: .str.split(), .str.extract()


4. 📈 Identifying Outliers


Numeric: Histograms and boxplots via pandas & Plotly Express
Categorical: Bar charts to catch rare/inconsistent categories
IQR method: Compute boundaries with Q1, Q3, and filter outliers


5. ✏️ Text Normalization


Capitalization: .str.lower(), .str.upper(), .str.title(), .apply(lambda)
Whitespace: .str.strip(), .lstrip(), .rstrip()
Punctuation: Remove special characters with .str.replace() + regex, re.sub()



🧰 Libraries

LibraryPurposepandasData loading, cleaning, manipulationplotly.expressInteractive histograms, boxplots, bar chartsreRegex-based text cleaning


🚀 Getting Started

1. Clone the repository

bashgit clone https://github.com/your-username/netflix-data-cleaning.git
cd netflix-data-cleaning

2. Install dependencies

bashpip install pandas plotly notebook

3. Add the dataset

Download netflix_titles.csv from Kaggle and place it in the project root.

4. Launch the notebook

bashjupyter notebook Project_3_Data_cleaning_with_pandas.ipynb


💡 Key Techniques

python# Missing data
df.isnull().sum()
df.fillna(mode_value, inplace=True)
df.dropna(subset=['director'])

# Outliers (IQR)
Q1, Q3 = df['minute'].quantile([0.25, 0.75])
IQR = Q3 - Q1
df[~((df['minute'] < Q1 - 1.5*IQR) | (df['minute'] > Q3 + 1.5*IQR))]

# Text normalization
df['title'] = df['title'].str.strip().str.title()
df['title'] = df['title'].apply(lambda x: re.sub('[^\w\s]', '', x))


📝 Notes


Outlier and duration analysis is scoped to type == 'Movie' rows (df_movie)
Several cells include commented-out alternatives to illustrate different approaches for the same task
