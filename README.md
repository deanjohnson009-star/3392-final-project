# 3392-final-project
3392 Final Project: Steam Games Analysis
BUS 3392A Group Project by Dean Johnson and Ari Zhuravleva

About: 
We analyzed the Kaggle Steam games dataset (version 110, downloaded November 17, 2026) to find out what makes a game popular. Our analysis covers popularity and free vs. paid games, genres and categories, older vs. newer games, and how reviews, recommendations, playtime and ownership are related.
Files
01_clean_Q1_Q2.ipynb (Dean): data cleaning, popularity tiers, Questions 1 and 2
02_Q3_Q4.ipynb (Ari): data cleaning, age groups, Questions 3 and 4

Research Questions:

Popularity: Which metrics define a popular game, does free vs. paid matter, and which games are the most popular?

Genres and categories: How do games differ across genres, categories, and genre and category combinations?

Older vs. newer games: Do older games get more positive or negative reviews, and does that change when adjusted for years since release?

Correlation: How are reviews, recommendations, playtime and ownership related to each other?


How to Run: 
Open a notebook in Google Colab (File -> Upload notebook)
Click Runtime -> Run all
The first cell downloads the dataset automatically. The first output should read (150012, 42)
The dataset is not stored in this repo because the file is about 200 MB.

Key Findings: 
Only 0.87% of games have over 1 million owners, and 7 of the top 10 most owned games are free
Adventure, Action and Sports games get the most reviews per game
Reviews and ownership are the most closely related metrics (Spearman 0.65)
