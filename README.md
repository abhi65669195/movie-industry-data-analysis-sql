# 🎬 Movie Industry Data Analysis and SQL Database Design

An end-to-end data analytics project that combines movie data from multiple sources, performs exploratory data analysis (EDA), and implements a normalized relational database using SQLite for advanced SQL analysis.

---

## 📌 Project Overview

This project demonstrates a complete data analytics workflow using Python, SQL, and SQLite. It integrates movie information from a static IMDb dataset and the OMDb API, performs extensive data cleaning and exploratory analysis, and stores the processed data in a normalized relational database for SQL-based querying.

The project showcases practical skills in:

- Data Collection
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Visualization
- Relational Database Design
- SQL Querying
- SQLite Database Development

---

## 🚀 Features

### Data Collection

- Imported movie data from the IMDb Movie Dataset
- Retrieved additional metadata from the OMDb API
- Combined multiple data sources into a unified dataset

### Data Cleaning

- Removed missing and duplicate records
- Converted data types
- Standardized categorical values
- Performed feature engineering
- Created rating groups
- Processed multi-valued genre fields

### Exploratory Data Analysis

- Revenue vs IMDb Rating analysis
- Genre-based revenue comparison
- Rating distribution analysis
- Award-winning movie analysis
- Correlation analysis
- Heatmaps
- WordCloud visualization
- Pivot tables
- Crosstab analysis

### Database Design

Designed a normalized SQLite database containing:

- Movies
- Genres
- MovieGenres
- Ratings
- Runtime
- BoxOffice

### SQL Analytics

Implemented SQL queries including:

- Top-rated movies
- Revenue by genre
- Movies longer than two hours with high ratings
- Genre frequency analysis
- Rating versus revenue analysis
- Average runtime by genre

### Database Views

Created reusable SQL views including:

- TopRatedMovies
- RevenueByGenre

---

# 🛠 Technologies Used

| Category | Technologies |
|----------|--------------|
| Programming | Python |
| Database | SQLite |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn, WordCloud |
| API | OMDb API |
| Notebook | Jupyter Notebook / Google Colab |
| SQL | SQLite SQL |

---

# 📂 Repository Structure

```
Movie-Industry-Data-Analysis/
│
├── data/
│   ├── IMDB-Movie-Data.csv
│   └── final_movie_data.csv
│
├── notebooks/
│   ├── 01_database_design_sqlite.ipynb
│   └── 02_data_collection_and_eda.ipynb
│
├── images/
│   ├── schema.png
│   ├── rating_vs_revenue.png
│   ├── genre_revenue.png
│   ├── heatmap_revenue_rating.png
│   ├── rating_distribution.png
│   ├── awards_vs_rating.png
│   └── wordcloud_awards.png
│
├── sql/
│   ├── database_schema.sql
│   └── analysis_queries.sql
│
├── outputs/
│   └── movies.db
│
├── requirements.txt
├── LICENSE
├── .gitignore
└── README.md
```

---

# 📊 Sample Visualizations

The project generates several visualizations, including:

- Revenue vs IMDb Rating Scatter Plot
- Average Revenue by Genre
- Revenue Heatmap
- Rating Distribution by Genre
- Awards vs IMDb Rating
- Awards WordCloud

---

# 🗄 Database Schema

The SQLite database contains six normalized tables.

| Table | Description |
|--------|-------------|
| Movies | Movie information |
| Genres | Genre master table |
| MovieGenres | Many-to-many relationship |
| Ratings | IMDb ratings |
| Runtime | Movie runtime |
| BoxOffice | Revenue information |

---

# 📈 Key Insights

- Genre has a stronger influence on box office revenue than IMDb rating.
- Action, Adventure, and Sci-Fi movies generate the highest average revenue.
- Award-winning movies generally receive higher IMDb ratings.
- Commercial success is influenced by multiple factors beyond audience ratings.
- A normalized relational database enables efficient SQL analysis of movie relationships.

---

# ▶️ Getting Started

## Clone the repository

```bash
git clone https://github.com/yourusername/Movie-Industry-Data-Analysis.git
```

---

## Install dependencies

```bash
pip install -r requirements.txt
```

---

## Run the notebooks

Open the notebooks in Jupyter Notebook or Google Colab.

Run in the following order:

1. `02_data_collection_and_eda.ipynb`
2. `01_database_design_sqlite.ipynb`

---

# 📚 Skills Demonstrated

- Python Programming
- Data Cleaning
- Data Wrangling
- Exploratory Data Analysis
- Feature Engineering
- REST API Integration
- Data Visualization
- SQLite
- SQL Joins
- SQL Views
- Database Design
- Relational Database Modeling
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

# 📄 License

This project is licensed under the MIT License.

---

# 👤 Author

**Abhiram S**

Master of Information Science (Distinction)

Massey University, New Zealand

Interested in Data Analytics, Machine Learning, Application Support, and Intelligent Automation.

---

⭐ If you found this project useful, consider giving it a star.