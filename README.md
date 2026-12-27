# Movie Recommendation System

A beginner-friendly recommendation system that suggests movies similar to a selected title using genre-based content similarity. It also includes a popularity baseline and an optional item-based collaborative filtering approach.

## Features

- Loads the MovieLens `ml-latest-small` dataset.
- Converts movie genres into binary feature vectors.
- Computes pairwise cosine similarity between movies.
- Provides `recommend(title, n=5)` with a clear message for unknown titles.
- Builds a popularity baseline using average ratings and a minimum rating-count threshold.
- Optionally computes item-item collaborative similarity from the user-rating matrix.
- Tests recommendations with three example movies.

## Dataset and licence

**MovieLens latest-small**, provided by GroupLens Research.

- Dataset page: https://grouplens.org/datasets/movielens/latest/
- Dataset download: https://files.grouplens.org/datasets/movielens/ml-latest-small.zip
- Dataset README and licence details are included in the downloaded archive, in `ml-latest-small/README.txt`.

Please review the dataset's README and licence terms before redistributing the dataset. This repository's notebook downloads the data at runtime and does not include a copy of the CSV files.

## Tech stack

- Python 3
- Google Colab / Jupyter Notebook
- Pandas and NumPy
- Matplotlib
- scikit-learn

## Run the project

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `movie_recommendation_system.ipynb`.
3. Select **Runtime → Run all**.
4. The notebook downloads MovieLens `ml-latest-small` and runs the recommendation examples.

For local use, install the dependencies:

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

## Recommendation approaches

### 1. Content-based filtering

Movie genres are converted into binary vectors. Cosine similarity measures how similar two genre vectors are. The `recommend(title, n=5)` function returns the most similar titles, excluding the input movie itself.

### 2. Popularity baseline

Movies are ranked by average rating, but only titles with at least 50 ratings are included. The minimum helps avoid ranking a movie highly based on very few ratings. The threshold is a simple project choice, not a universal standard.

### 3. Item-based collaborative filtering (optional)

A user–movie rating matrix is used to calculate similarity between movie rating patterns. This can discover relationships beyond shared genres, but the notebook uses a simple zero-filled matrix and has limitations.

## Example outputs

Run the notebook to generate actual recommendations and similarity scores for:
- `Toy Story (1995)`
- `Jumanji (1995)`
- `Heat (1995)`

Add screenshots or copied outputs from your run here. Do not invent recommendation results.

## Cold-start limitation

Content-based filtering can work for a movie in the catalogue when its metadata is available, but it cannot recommend a new movie until its metadata is added. Collaborative filtering struggles with new movies that have no ratings and new users who have not rated anything. A popularity-based fallback can help when personalization data is missing.

## Project structure

```text
movie-recommendation-system/
├── movie_recommendation_system.ipynb
└── README.md
```

## Notes

- The dataset is downloaded from GroupLens when the notebook runs.
- The notebook does not redistribute MovieLens CSV files.
- The popularity threshold is 50 ratings.
- Collaborative filtering is included as an optional educational extension.
