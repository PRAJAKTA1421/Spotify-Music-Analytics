<div align="center">

# 🎧 Spotify Music Analytics Dashboard

**An end-to-end data analytics project exploring Spotify playlist tracks, artists, genres, popularity trends, release timelines, and audio features using Python (EDA) and Power BI.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Spotify](https://img.shields.io/badge/Spotify-Music%20Analytics-1DB954?style=for-the-badge&logo=spotify&logoColor=white)

</div>

---

## 📊 Dashboard Preview

![Spotify Music Analytics Dashboard](Image/dashboard.png)

---

## 📌 Project Overview

The **Spotify Music Analytics Dashboard** transforms raw Spotify playlist track metadata into actionable musical and analytical insights. Using **Python** for data cleaning, feature engineering, and Exploratory Data Analysis (EDA), paired with **Power BI** for interactive visual storytelling in a Spotify-inspired dark-green theme, this project uncovers patterns across genres, artist productivity, track popularity, duration distributions, and audio attributes.

> **Note:** This project analyzes Spotify playlist track metadata and audio features (`32,833` records), rather than individual user streaming logs or real-time listener history.

---

## 🎯 Objectives

- Analyze the distribution of tracks across **6 main genres** and **24 subgenres**.
- Identify top-performing tracks and the most prolific artists in the dataset.
- Examine track popularity distributions and category breakdowns.
- Explore release-year trends across decades up to 2020.
- Compare audio features (**danceability, energy, valence, acousticness, loudness, tempo**) across genres.
- Deliver an interactive, slicer-driven **Power BI dashboard** alongside a documented **Python EDA notebook**, **PDF report**, and **presentation deck**.

---

## 🗂️ Dataset Overview

| Attribute | Details |
| :--- | :--- |
| **Dataset** | Spotify Playlist Tracks Dataset |
| **Cleaned File** | [`Dataset/spotify_cleaned.csv`](Dataset/spotify_cleaned.csv) |
| **Total Records** | `32,833` tracks |
| **Schema** | `23` original columns → `28` cleaned & engineered columns |
| **Unique Artists** | `10,692` |
| **Genres / Subgenres** | `6` main genres (`edm`, `rap`, `pop`, `r&b`, `latin`, `rock`) / `24` subgenres |

### Key Features & Engineered Columns
- **Track & Album Metadata:** `track_id`, `track_name`, `track_artist`, `track_popularity`, `track_album_id`, `track_album_name`, `track_album_release_date`
- **Playlist Classification:** `playlist_name`, `playlist_id`, `playlist_genre`, `playlist_subgenre`
- **Audio Characteristics:** `danceability`, `energy`, `key`, `loudness`, `mode`, `speechiness`, `acousticness`, `instrumentalness`, `liveness`, `valence`, `tempo`, `duration_ms`
- **Derived Columns:** `duration_min`, `release_year`, `release_month`, `popularity_category`, `duration_category`

---

## 🛠️ Tools & Technologies

| Tool / Library | Role in Project |
| :--- | :--- |
| **Python** | End-to-end data preprocessing and exploratory analysis |
| **Pandas & NumPy** | Missing value handling, duplicate checks, feature engineering, aggregations |
| **Matplotlib** | Exploratory charts and visual validation during EDA |
| **Power BI & DAX** | Interactive dashboard design, KPI cards, slicers, and custom measures |
| **CSV / Excel** | Cleaned dataset storage and data inspection |

---

## 🔍 Data Cleaning & EDA Workflow

Inside [`Python/Spotify_listening_behavior_analysis.ipynb`](Python/Spotify_listening_behavior_analysis.ipynb), the dataset undergoes structured preprocessing and **15 exploratory analyses**:

1. **Data Cleaning & Feature Engineering:**
   - Inspected schema, data types, missing values, and duplicate records.
   - Removed rows with missing track names or artist names and validated popularity ranges (`0–100`).
   - Converted `duration_ms` into `duration_min` and extracted `release_year` and `release_month`.
   - Engineered `popularity_category` (`Very Low`, `Low`, `Medium`, `High`, `Very High`) and `duration_category` (`Under 2 min`, `2–3 min`, `3–4 min`, `4–5 min`, `Above 5 min`).
2. **Exploratory Data Analysis Highlights:**
   - Dataset overview & KPI calculations
   - Genre and subgenre distribution analysis
   - Top 10 artists by track count & artist-wise popularity
   - Top popular tracks & overall popularity distribution
   - Audio feature summaries & correlation with popularity
   - Release-year trends & genre-wise comparisons (popularity, duration, and audio features)

---

## 📈 Key Insights & Findings

| Metric / Analysis | Key Finding |
| :--- | :--- |
| **Total Tracks** | `32,833` |
| **Unique Artists** | `10,692` |
| **Average Popularity** | `42.48` |
| **Average Track Duration** | `3.76 minutes` |
| **Average Energy / Danceability** | `0.70` energy · `0.65` danceability |
| **Most Represented Genre** | **EDM** — `6,043` tracks (`18.41%`) |
| **Highest Average Popularity** | **Pop** — `47.74` average popularity |
| **Highest Average Energy** | **EDM** — `0.802` average energy |
| **Highest Danceability** | **Rap** — `0.718` average danceability |
| **Longest Average Duration** | **Rock** — `4.14 minutes` |
| **Most Common Duration Range** | **3–4 minutes** — `15,987` tracks (`48.69%`) |
| **Top Release Year** | **2019** — `9,081` tracks |

### 💡 Summary Takeaways
- **Pop** leads all genres in average track popularity (`47.74`), followed closely by **Latin**.
- **EDM** has both the largest track share (`18.41%`) and the highest average energy (`0.802`).
- **Rap** dominates in average danceability (`0.718`), while **Rock** features the longest average track duration (`4.14 min`).
- Nearly half of all tracks (`48.69%`) fall into the **3–4 minute** duration sweet spot, and **2019** accounts for the highest release volume in the dataset.
- Top represented artists include **Martin Garrix** (`161` tracks), **Queen** (`136`), **The Chainsmokers** (`123`), and **David Guetta** (`110`).

---

## 📁 Project Structure

```text
Spotify-Music-Analytics/
├── Dataset/
│   └── spotify_cleaned.csv                          # Cleaned & feature-engineered Spotify dataset (32,833 rows)
├── Image/
│   └── dashboard.png                                # Power BI dashboard preview screenshot
├── PowerBI/
│   └── Spotify_Music_Analytics.pbix                 # Interactive Power BI dashboard file
├── Presentation/
│   └── Spotify_Music_Analytics_Presentation.pptx    # Project presentation slides
├── Python/
│   └── Spotify_listening_behavior_analysis.ipynb    # Data cleaning & 15-part EDA notebook
├── report/
│   └── Spotify_Music_Analytics_Report.pdf           # Detailed project documentation & insights report
└── README.md
```

---

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/PRAJAKTA1421/Spotify-Music-Analytics.git
   cd Spotify-Music-Analytics
   ```
2. **Install Python dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. **Explore the Dashboard, Notebook & Report**
   - Open `PowerBI/Spotify_Music_Analytics.pbix` in **Microsoft Power BI Desktop** and interact with the **Genre** and **Release Year** slicers.
   - Open `Python/Spotify_listening_behavior_analysis.ipynb` in Jupyter Notebook, VS Code, or Google Colab to run the cleaning and EDA steps.
   - View `report/Spotify_Music_Analytics_Report.pdf` and `Presentation/Spotify_Music_Analytics_Presentation.pptx` for the full analytical summary.

---

## 🔮 Future Enhancements

- Deeper artist-level and subgenre-level comparative analytics.
- Predictive modeling (regression/classification) to estimate track popularity from audio features.
- Integration with live Spotify Web API data for continuously updated playlist tracking.

---

## 👩‍💻 Author

**Prajakta Patil**  
*B.Tech – Computer Science & Engineering (Data Science)*  
GitHub: [@PRAJAKTA1421](https://github.com/PRAJAKTA1421)
