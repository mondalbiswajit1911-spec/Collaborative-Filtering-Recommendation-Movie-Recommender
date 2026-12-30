# Collaborative Filtering Recommendation ( Movie Recommender )

A personalized movie-recommendation engine built with **Collaborative Filtering via Matrix Factorization (Singular Value Decomposition / SVD)**.

## What this project does

Decomposes a sparse user–item rating matrix into dense latent-factor spaces using SVD, predicts unobserved ratings, and generates top-*N* personalized movie recommendations — for both existing users and newly onboarded (cold-start) users.

## Repository contents

| File | Purpose |
|------|---------|
| `Movie_Recommender_Collaborative_Filtering.ipynb` | Single notebook  — the entire project, end to end |
| `Movie_Ratings.xlsx` | MovieLens input data (movies, users, ratings, citation sheets) |
| `README.md` | This file |

> **One file, all steps:** everything below runs inside the single Jupyter notebook — no separate scripts.

## How it works (step by step, inside the notebook)

1. **Load data** — read `Movie_Ratings.xlsx` (movies, users, ratings, citation sheets).
2. **Exploratory Data Analysis** — rating distributions, ratings per user/movie , value counts.
3. **Data cleaning** — handle missing values, remove duplicate ratings, clamp ratings to [1, 5], filter to valid users/movies.
4. **Build user–item rating matrix** — pivot users × movies; fill missing values with user mean / global mean.
5. **Train / test split** — hold out 20% of observed ratings (stratified by rating) for evaluation.
6. **Matrix factorization via SVD** — `TruncatedSVD` learns latent user and item factors (50 factors by default).
7. **Evaluate** — RMSE and MAE on held-out ratings vs. a global-mean baseline.
8. **Top-*N* recommendations for existing users** — predict unseen ratings, exclude already-rated movies.
9. **Recommendations for new users (cold-start)** — least-squares projection of the new user's partial ratings onto the learned item factors; fall back to most-popular movies if no ratings given.
10. **Visualizations** — rating distribution, ratings per user/movie, predicted-vs-actual scatter, SVD explained-variance curve.
11. **Conclusion & summary** — dataset stats, RMSE/MAE, how it works.

## Key results (MovieLens data)

- **Movies:** 1,683  
- **Users:** 943  
- **Ratings:** 100,000  
- **Matrix sparsity:** ~93.70%  
- **Latent factors:** 50  
- **Test RMSE:** ~1.13  
- **Test MAE:** ~0.90  

Lower RMSE/MAE = better rating predictions; the top-*N* lists are the personalized recommendations served to each user.

## Requirements

```text
pandas
numpy
scikit-learn
matplotlib
seaborn
openpyxl
```

The notebook auto-installs any missing package at the top.

## How to run

1. Open `Movie_Recommender_Collaborative_Filtering.ipynb` in Jupyter, VS Code, or Google Colab.
2. Run all cells top to bottom.
3. The notebook loads `Movie_Ratings.xlsx` from the same folder, trains the SVD model, evaluates it, and prints recommendations.

## Data source

MovieLens dataset — F. Maxwell Harper and Joseph A. Konstan. 2015. The MovieLens Datasets: History and Context. ACM Transactions on Interactive Intelligent Systems (TiiS) 5, 4, Article 19 (December 2015), 19 pages. DOI: https://doi.org/10.1145/2827872

## License

MIT
