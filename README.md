# 🎶 Spotify Tracks Analytics: 2022–23 Insights

A comprehensive exploratory data analysis (EDA) project investigating audio features, track popularity, genre distributions, and artist catalogs using the Spotify Tracks Dataset.

---

## 📌 Project Overview
This project focuses on cleaning, standardizing, and analyzing a 114,000-track Spotify dataset across 114 music genres. Through structured data wrangling and visualization, it uncovers patterns in track popularity, artist productivity, explicit content trends, and genre performance.

---

## 📊 Dataset Description
The dataset is loaded directly from Hugging Face (`maharshipandya/spotify-tracks-dataset`) and contains **114,000 records** and **21 columns**:[cite: 4]

* **Identifiers & Metadata:** `Track_Id`, `Artists`, `Album_Name`, `Track_Name`, `Track_Genre`[cite: 5]
* **Engagement & Performance:** `Popularity` (0–100 score), `Duration_Min`, `Explicit` (Boolean)[cite: 4, 5]
* **Audio Features:** `Danceability`, `Energy`, `Key`, `Loudness`, `Mode`, `Speechiness`, `Acousticness`, `Instrumentalness`, `Liveness`, `Valence`, `Tempo`, `Time_Signature`[cite: 4, 5]

---

## 🛠️ Data Preprocessing & Cleaning
1. **Handling Missing Values:** Identified and dropped rows with null artist/album/track fields.[cite: 5]
2. **Feature Engineering & Transformation:**
   * Converted track duration from milliseconds (`duration_ms`) to minutes (`duration_min`) using `pd.to_timedelta`.[cite: 5]
   * Converted the binary `mode` column into a boolean indicator.[cite: 5]
3. **Data Hygiene:**
   * Dropped redundant indexing columns (`Unnamed: 0`).[cite: 5]
   * Standardized column header casing using title-casing and whitespace trimming.[cite: 5]
4. **Export:** Exported the final processed dataset as `Clean Spotify Dataset.csv`.[cite: 5]

---

## 📈 Key Insights & Exploratory Data Analysis

* **Top Popular Songs:** Analyzed top-ranked tracks based on Spotify popularity score (e.g., *Unholy* by Sam Smith & Kim Petras ranking at 100).
* **Highest-Performing Genres:** Evaluated mean popularity across genres, highlighting categories such as `pop-film`, `k-pop`, and `chill` as top performers.[cite: 6]
* **Highest Average Popularity by Artist:** Evaluated artist-level popularity averages (e.g., *Sam Smith;Kim Petras*, *Bizarrap;Quevedo*, *Manuel Turizo*).[cite: 6]
* **Explicit vs. Non-Explicit Tracks:** Compared popularity averages and track volume across explicit vs. clean tracks using aggregations and pie charts.[cite: 6]
* **Catalog Exploration:** Identified the most prolific artists across the dataset (e.g., *The Beatles*, *George Jones*, *Stevie Wonder*).[cite: 6]

---

## 📁 Repository Structure
```text
├── 1. Dataset Overview .ipynb              # Dataset loading, column descriptions & summary statistics
├── 2. Data Cleaning.ipynb                  # Handling nulls, typecasting, column formatting & CSV export
├── 3. 5 Meaningful Analytical Questions.ipynb # Analytical queries, Seaborn/Matplotlib visualizations & insights
├── Clean Spotify Dataset.csv               # Cleaned and standardized export dataset
└── README.md                               # Project documentation
