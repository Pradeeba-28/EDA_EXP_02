**Netflix Shows & Movies**

**Aim**

To analyze Netflix dataset and compare movies vs TV shows, top producing countries, and release year trends.

**Procedure / Algorithm**

  1)Load dataset (netflix_titles.csv).
  2)Count movies vs TV shows.
  3)Group by country → top contributors.
  4)Create pivot table (release year vs type).
  5)Visualize with bar & line charts.

**Program**
**Part A - Basic and Intermediate data analysis**
1. Load and explore Dataset
```python
import pandas as pd
import numpy as np
df = pd.read_csv("netflix_titles.csv")

print(df.head())
print(df.tail())
print(df.shape)
print(df.columns)
print(df.dtypes)
df.info()
print(df.describe())
```

2. Analyze missing values
```python
# Identify missing values
print(df.isnull().sum())

# Calculate missing value percentages
print((df.isnull().sum() / len(df)) * 100)

# Create a DataFrame by dropping rows with missing director and country
df_dropped = df.dropna(subset=["director", "country"])
print(df_dropped.shape)

# Fill missing values
df["director"] = df["director"].fillna("Unknown")
df["country"] = df["country"].fillna("Unknown")
df["cast"] = df["cast"].fillna("Unknown")
df["rating"] = df["rating"].fillna("Unknown")

print(df.isnull().sum())
```

3.Perform data indexing and selection
```python
# Display selected columns
print(df[["title", "country", "release_year"]])

# Retrieve rows from index 100 to 120
print(df.iloc[100:121])

# Label-based indexing using loc
print(df.loc[100:120, ["title", "country", "release_year"]])

# Position-based indexing using iloc
print(df.iloc[100:121, [2, 5, 7]])
```

4.Create new columns
```python
# Display selected columns
print(df[["title", "country", "release_year"]])

# Retrieve rows from index 100 to 120
print(df.iloc[100:121])

# Label-based indexing using loc
print(df.loc[100:120, ["title", "country", "release_year"]])

# Position-based indexing using iloc
print(df.iloc[100:121, [2, 5, 7]])
```
Q4. Create New Columns
```python
# Create Movie Age column
df["Movie Age"] = pd.Timestamp.now().year - df["release_year"]

# Create Is Recent Content column (released within the last 5 years)
df["Is Recent Content"] = df["release_year"] >= pd.Timestamp.now().year - 5

# Calculate average Movie Age
print("Average Movie Age:", df["Movie Age"].mean())

# Find oldest content
print("Oldest Content:")
print(df.loc[df["release_year"].idxmin(), ["title", "release_year"]])

# Find newest content
print("Newest Content:")
print(df.loc[df["release_year"].idxmax(), ["title", "release_year"]])
```
5. Perform Dataframe sorting and ranking
```python
# Sort by release year in ascending order
print(df.sort_values("release_year", ascending=True))

# Sort by release year in descending order
print(df.sort_values("release_year", ascending=False))

# Top 10 most recently released titles
print(df.nlargest(10, "release_year")[["title", "release_year"]])

# Top 10 oldest titles
print(df.nsmallest(10, "release_year")[["title", "release_year"]])
```

6. Analyze duplicate records
```python
# Identify duplicate records
print(df.duplicated())

# Count duplicate rows
print("Number of duplicates:", df.duplicated().sum())

# Remove duplicate records
df_no_duplicates = df.drop_duplicates()

print("Shape after removing duplicates:", df_no_duplicates.shape)
```

7. Combine dataframes
```python
# Identify duplicate records
print(df.duplicated())

# Count duplicate rows
print("Number of duplicates:", df.duplicated().sum())

# Remove duplicate records
df_no_duplicates = df.drop_duplicates()

print("Shape after removing duplicates:", df_no_duplicates.shape)

Q7. Combine DataFrames

# Separate Movies and TV Shows
movies = df[df["type"] == "Movie"]
tv_shows = df[df["type"] == "TV Show"]

# Concatenate Movies and TV Shows
combined_df = pd.concat([movies, tv_shows], ignore_index=True)

print(combined_df)

# Create Title and Director DataFrame
title_director = df[["title", "director"]].drop_duplicates()

# Create Title and Country DataFrame
title_country = df[["title", "country"]].drop_duplicates()

# Merge both DataFrames using title
merged_df = pd.merge(title_director, title_country, on="title")

print(merged_df)
```

8. Perform basic statistical analysis
```python
# Minimum release year
print("Minimum:", df["release_year"].min())

# Maximum release year
print("Maximum:", df["release_year"].max())

# Mean release year
print("Mean:", df["release_year"].mean())

# Median release year
print("Median:", df["release_year"].median())

# Standard deviation
print("Standard Deviation:", df["release_year"].std())

# Distribution of content based on release year
print(df["release_year"].value_counts().sort_index())
```
**Part B - Advanced data analysis**  
9. Cast analysis using GroupBy
```python
cast_df = df[df["cast"] != "Unknown"][["title", "cast"]].copy()

cast_df["actor"] = cast_df["cast"].str.split(",")

cast_df = cast_df.explode("actor")

cast_df["actor"] = cast_df["actor"].str.strip()

actor_count = cast_df.groupby("actor")["title"].nunique()

print(actor_count.sort_values(ascending=False).head(10))
```
10. Duration Analysis using GroupBy and Pivot Table
```python
duration_df = df[["title", "type", "duration"]].copy()

duration_df["Movie Runtime"] = pd.to_numeric(
    duration_df["duration"].str.extract(r"(\d+)\s*min", expand=False)
)

duration_df["Seasons"] = pd.to_numeric(
    duration_df["duration"].str.extract(r"(\d+)\s*Season", expand=False)
)

movie_duration = duration_df[duration_df["type"] == "Movie"]
show_duration = duration_df[duration_df["type"] == "TV Show"]

print(movie_duration["Movie Runtime"].describe())

print("Mean:", movie_duration["Movie Runtime"].mean())
print("Median:", movie_duration["Movie Runtime"].median())
print("Minimum:", movie_duration["Movie Runtime"].min())
print("Maximum:", movie_duration["Movie Runtime"].max())

print(show_duration.groupby("Seasons")["title"].count())

Q1 = movie_duration["Movie Runtime"].quantile(0.25)
Q3 = movie_duration["Movie Runtime"].quantile(0.75)
IQR = Q3 - Q1

print("IQR:", IQR)

outliers = movie_duration[
    (movie_duration["Movie Runtime"] < Q1 - 1.5 * IQR) |
    (movie_duration["Movie Runtime"] > Q3 + 1.5 * IQR)
]

print(outliers[["title", "Movie Runtime"]])

duration_pivot = pd.pivot_table(
    duration_df,
    index="type",
    values=["Movie Runtime", "Seasons"],
    aggfunc="mean"
)

print(duration_pivot)
```
11. Country and Genre Analysis using GroupBy and Pivot Table
```python
country_df = df[["title", "type", "country"]].copy()

country_df["country"] = country_df["country"].str.split(",")
country_df = country_df.explode("country")
country_df["country"] = country_df["country"].str.strip()

top_countries = country_df.groupby("country")["title"].nunique()

print(top_countries.sort_values(ascending=False).head(10))

genre_df = df[["title", "type", "listed_in"]].copy()

genre_df["genre"] = genre_df["listed_in"].str.split(",")
genre_df = genre_df.explode("genre")
genre_df["genre"] = genre_df["genre"].str.strip()

top_genres = genre_df.groupby("genre")["title"].nunique()

print(top_genres.sort_values(ascending=False).head(10))

genre_pivot = pd.pivot_table(
    genre_df,
    index="genre",
    columns="type",
    values="title",
    aggfunc="nunique",
    fill_value=0
)

print(genre_pivot)
```
12. Relationship Analysis using MultiIndex and Pivot Table
```python
relationship_df = df[["title", "type", "rating", "country", "release_year"]].copy()

relationship_df["country"] = relationship_df["country"].str.split(",")
relationship_df = relationship_df.explode("country")
relationship_df["country"] = relationship_df["country"].str.strip()

multi_df = relationship_df.set_index(["country", "type"])

country_type = multi_df.groupby(level=["country", "type"])["title"].nunique()

print(country_type)

print(country_type.loc[country_type.index[0]])

rating_distribution = df.groupby(["type", "rating"])["title"].nunique()

print(rating_distribution)

rating_pivot = pd.pivot_table(
    df,
    index="rating",
    columns="type",
    values="title",
    aggfunc="nunique",
    fill_value=0
)

print(rating_pivot)

country_rating_pivot = pd.pivot_table(
    relationship_df,
    index="country",
    columns=["type", "rating"],
    values="title",
    aggfunc="nunique",
    fill_value=0
)

print(country_rating_pivot)

year_pivot = pd.pivot_table(
    df,
    index="release_year",
    columns="type",
    values="title",
    aggfunc="count",
    fill_value=0
)

print(year_pivot)

print(country_type.unstack(fill_value=0))
```

**Ouptut**

**Result**
Helps Netflix in content planning & investments.
