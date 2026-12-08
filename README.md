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
```python

import pandas as pd
import numpy as np
df = pd.read_csv("netflix_titles.csv")

# PART A – BASIC AND INTERMEDIATE DATA ANALYSIS

# Q1. Load and Explore Dataset
print("Q1")
print(df.head(), df.tail(), df.shape, df.columns, df.dtypes)
df.info()
print(df.describe())

# Q2. Missing Values
print("\nQ2")
print(df.isnull().sum())
print(df.isnull().mean() * 100)

df_dropped = df.dropna(subset=["director", "country"])

df[["director", "country", "cast", "rating"]] = df[
    ["director", "country", "cast", "rating"]
].fillna("Unknown")

# Q3. Indexing and Selection
print("\nQ3")
print(df[["title", "country", "release_year"]].head())
print(df.loc[100:120, ["title", "country", "release_year"]].head())
print(df.iloc[100:121, [2, 5, 7]].head())

# Q4. Create New Columns
print("\nQ4")
df["Movie Age"] = 2026 - df["release_year"]
df["Is Recent Content"] = df["release_year"] >= 2021

print(df["Movie Age"].mean())
print(df.loc[df["release_year"].idxmin(), "title"])
print(df.loc[df["release_year"].idxmax(), "title"])

# Q5. Sorting and Ranking
print("\nQ5")
print(df.sort_values("release_year").head(10))
print(df.sort_values("release_year", ascending=False).head(10))
print(df.nlargest(10, "release_year")[["title", "release_year"]])
print(df.nsmallest(10, "release_year")[["title", "release_year"]])

# Q6. Duplicate Records
print("\nQ6")
print(df.duplicated().sum())
df_no_duplicates = df.drop_duplicates()

# Q7. Combine DataFrames
print("\nQ7")
movies = df[df["type"] == "Movie"]
tv_shows = df[df["type"] == "TV Show"]

combined = pd.concat([movies, tv_shows])
merged = pd.merge(df[["title", "director"]],
                  df[["title", "country"]], on="title")

print(combined.head())
print(merged.head())

# Q8. Statistical Analysis
print("\nQ8")
print(df["release_year"].agg(["min", "max", "mean", "median", "std"]))
print(df["release_year"].value_counts().head(10))
```

```python
# PART B – ADVANCED DATA ANALYSIS

# Q9. Cast Analysis
print("\nQ9")
actors = df[df["cast"] != "Unknown"][["title", "cast"]].copy()
actors["cast"] = actors["cast"].str.split(",")
actors = actors.explode("cast")
actors["cast"] = actors["cast"].str.strip()

print(actors.groupby("cast")["title"].nunique().nlargest(10))


# Q10. Duration Analysis
print("\nQ10")
df["Runtime"] = pd.to_numeric(df["duration"].str.extract(r"(\d+)\s*min")[0])
df["Seasons"] = pd.to_numeric(df["duration"].str.extract(r"(\d+)\s*Seasons?")[0])

movies = df[df["type"] == "Movie"]
shows = df[df["type"] == "TV Show"]

print(movies["Runtime"].agg(["mean", "median", "min", "max"]))
print(shows.groupby("Seasons")["title"].count())

Q1 = movies["Runtime"].quantile(0.25)
Q3 = movies["Runtime"].quantile(0.75)
IQR = Q3 - Q1

print(movies[(movies["Runtime"] < Q1 - 1.5*IQR) |
             (movies["Runtime"] > Q3 + 1.5*IQR)][["title", "Runtime"]].head())

print(df.pivot_table(index="type", values=["Runtime", "Seasons"]))


# Q11. Country and Genre Analysis
print("\nQ11")
countries = df[df["country"] != "Unknown"][["title", "country", "type"]].copy()
countries["country"] = countries["country"].str.split(",")
countries = countries.explode("country")
countries["country"] = countries["country"].str.strip()

print(countries.groupby("country")["title"].nunique().nlargest(10))

genres = df[["title", "type", "listed_in"]].copy()
genres["listed_in"] = genres["listed_in"].str.split(",")
genres = genres.explode("listed_in")
genres["listed_in"] = genres["listed_in"].str.strip()

print(genres["listed_in"].value_counts().head(10))
print(genres.pivot_table(index="listed_in", columns="type",
                         values="title", aggfunc="nunique", fill_value=0).head(10))


# Q12. Relationship Analysis
print("\nQ12")
rel = df[df["country"] != "Unknown"][
    ["title", "country", "type", "rating", "release_year"]
].copy()

rel["country"] = rel["country"].str.split(",")
rel = rel.explode("country")
rel["country"] = rel["country"].str.strip()

multi = rel.set_index(["country", "type"])

print(multi.groupby(level=[0, 1])["title"].nunique().head(10))
print(multi.loc[multi.index[0]])

print(df.pivot_table(index="rating", columns="type",
                     values="title", aggfunc="nunique", fill_value=0))

print(rel.pivot_table(index="country", columns=["type", "rating"],
                      values="title", aggfunc="nunique", fill_value=0).head(10))

year_pivot = df.pivot_table(index="release_year", columns="type",
                            values="title", aggfunc="count", fill_value=0)
print(year_pivot.tail(10))

print(multi.groupby(level=[0, 1])["title"].nunique().unstack(fill_value=0).head(10))

print("\nALL QUESTIONS COMPLETED!")

```

**Ouptut**

**Result**
Helps Netflix in content planning & investments.
