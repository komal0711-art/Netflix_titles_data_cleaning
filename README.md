# 🎬 Netflix Titles: Data Cleaning Project

> Turning a raw Netflix catalogue into a consistent, analysis-ready dataset.

## 📌 Overview
Raw data often contains blank fields, extra spaces and inconsistent formats that can distort analysis. This project cleans a dataset of Netflix movies and TV shows so it can be explored reliably, and documents what was changed and why.

## 📂 Data Links
| Resource | Link |
|---|---|
| Original source | [Netflix TV Shows and Movies (Kaggle)](https://www.kaggle.com/datasets/victorsoeiro/netflix-tv-shows-and-movies) |
| Raw data | [Open raw dataset](https://drive.google.com/file/d/1XZ8K1osl7nJkvh85XsxUMU-TC0IsCGkN/view?usp=sharing) |
| Cleaned data | [Open cleaned dataset](https://docs.google.com/spreadsheets/d/11mYYox3AHJBbw41pTC8aL3y2lY7zNl-z/edit?usp=sharing&ouid=103059931831898748246&rtpof=true&sd=true) |

## 📊 About the Dataset
The data covers **3,744 movies and 2,106 TV shows** released from 1945 to 2022: **5,850 rows and 15 columns**.

| Group | Fields |
|---|---|
| Title details | ID, title, type, description, release year |
| Content details | Age certification, runtime, genres, production countries, seasons |
| Audience response | IMDb ID, IMDb score and votes, TMDB popularity and score |

## 🛠️ Tools
- **Python (pandas):** data cleaning
- **Google Sheets:** viewing and sharing

## 🧹 Cleaning Process
1. **Duplicate check:** Compared rows, IDs and title details. No duplicates were found.
2. **Text cleanup:** Removed extra spaces from 163 title and description cells.
3. **Missing text:** Added clear labels so blanks are not mistaken for errors.
4. **Logical fixes:** Set seasons to 0 for movies and blanked 14 impossible zero-minute runtimes.
5. **Standardisation:** Made type, genre, country and number formats consistent.
6. **Unknown values:** Left unknown scores, votes and popularity blank, since estimates could bias results.

## ❓ Questions to Explore
1. Does Netflix have more movies or TV shows, and how has that mix changed by release year?
2. Which genres appear most often, and which have the highest average IMDb score?
3. Which production countries contribute the most titles?
4. How do IMDb and TMDB scores differ between movies and TV shows?
5. Do longer movies, or shows with more seasons, get higher scores or more votes?

## 🚀 Next Steps
- Perform exploratory data analysis to answer the questions above
- Visualise trends by type, genre, country and release year
