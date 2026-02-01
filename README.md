# Movie Recommender & Analyzer (CLI + Notebook)

A Python project that loads an IMDb-style movie dataset, cleans it, and provides a simple **command-line interface (CLI)** to explore movies, search by title, and generate genre-based recommendations.

This project started as a Jupyter Notebook and was extended into an interactive menu-based app.

---

## Features

- **Load & clean dataset**
  - Drops unused columns
  - Converts types (year, runtime, ratings, votes)
  - Handles missing / invalid values
- **Preview & basic statistics**
  - Dataset preview (head/info)
  - Counts and summary stats
- **Search by title**
  - Case-insensitive partial match search
  - Sort by rating and votes
- **Top movies**
  - Shows top-rated movies (ties broken by vote count)
- **Genre-based recommendations**
  - Filter by genre keyword (e.g., `Drama`, `Action`)
  - Filter by minimum IMDb rating (default 8.0)
  - Sort by rating then votes
- **Watchlist management**
  - Add/remove titles
  - View watchlist
  - Watchlist summary
- **Export results**
  - Save cleaned dataset to CSV
  - Save last recommendations to CSV
  - Save watchlist to CSV

