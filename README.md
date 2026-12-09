# Predicting Worldwide Box Office Gross from Film Characteristics

Author: Maina Macharia

## Business question

Before a film earns anything, how well can its basic characteristics (runtime, market, certificate, genre and release year) predict its worldwide gross, and does knowing the budget make a clear difference?

## Summary

* Built a model on 15,197 films released from 2000 to 2019 with a worldwide gross reported in US dollars.
* Predicted the base 10 logarithm of gross, because raw gross is extremely skewed (from 1,000 dollars to about 2.9 billion).
* Compared a baseline, linear regression, random forest and gradient boosting on films the models had never seen.
* Gradient boosting was best. A baseline that always guesses the average is typically off by a factor of 14.1. Gradient boosting is typically off by a factor of 4.4, and explains 63.9% of the variation in log gross.
* On the 5,636 films with a usable budget, adding budget cut the typical miss from 3.9 to 3.3 and raised R2 from 0.677 to 0.739, measured on the same test films.
* A stricter model, with every input tied to post release attention or missing records removed, still reached an R2 of 0.594.

## Data

The source is the Kaggle dataset IMDb Movies by Year (1920 to 2026): https://www.kaggle.com/datasets/raedaddala/imdb-movies-by-year-1920-2026

The dataset is shared on Kaggle under the MIT license. It is a zip file with one CSV per year (107 files) and a data dictionary describing 98 columns per film. Each year contributes exactly 1,000 films, and according to the data dictionary they are ranked by US box office gross. The sample is therefore the top 1,000 films per year by US gross, not every film made.

The dataset is large, so it is not stored in this repository. To reproduce the project, download the zip from the Kaggle link and extract it into a folder named `movies_data`.

## Approach

### 1. Choose the films

* Combined the yearly files into one table of 107,000 films, then removed one duplicated film.
* Money data is sparse before 2000 (budget missing for 86% to 97% of films before 1980, gross missing for 93% to 99%), so the model uses films from 2000 to 2019. The 2020s were left out because their figures look incomplete.
* Kept films with a worldwide gross in US dollars, which avoids comparing dollars with other currencies without conversion: 15,295 films.
* Dropped 98 films with a gross under 1,000 dollars, because I cannot tell whether such figures are real releases or incomplete records. Remaining: 15,197 films.

### 2. Target

The base 10 logarithm of worldwide gross. Because it is a logarithm, errors are measured in powers of 10. The tables below also show a typical miss factor, which is 10 raised to the average error. A factor of 4.4 means a typical prediction is about 4.4 times too high or too low.

### 3. Inputs (99)

| Group | Inputs |
|---|---|
| Numeric (8) | runtime, release year, number of genres, cast size, number of plot keywords, adult flag, number of countries, number of languages |
| Genre (20) | yes or no columns for genres appearing in at least 300 films |
| Country (14) and language (11) | yes or no columns for countries and languages appearing in at least 300 films |
| Release month (13) | 12 months plus an unknown category |
| Parental guide (25) | 5 columns (sex and nudity, violence, profanity, alcohol and drugs, frightening scenes), each with none, mild, moderate, severe and unknown |
| Certificate (8) | R, PG-13, PG, G, unrated, TV ratings, other and unknown |

Runtime was capped at 240 minutes. Missing runtime and cast size were filled with the median.

### 4. What was left out on purpose

These columns would leak the answer or are results of release, so they are not inputs:
* `listing_rank`, because IMDb ranks these films by US gross
* US and Canada gross and opening weekend gross, which are parts of the same revenue
* IMDb rating, number of votes, Metacritic score, award wins and nominations

### 5. Budget

Only 5,636 films have a US dollar budget of at least 10,000 dollars (18 films with smaller budgets were removed as implausible). So there are two setups:
* **A:** all 15,197 films, without budget
* **B:** the 5,636 films with a budget, scored twice on the same split, once without and once with the budget

### 6. Train and test split

An 80/20 random split with `random_state=42`. Setup A: 12,157 training films and 3,040 test films. Setup B: 4,508 training films and 1,128 test films. The test films were used only for scoring.

## Results

| Setup | Model | MAE (log10) | Typical miss factor | R2 |
|---|---|---|---|---|
| A: all films, no budget | Baseline (average) | 1.149 | 14.1 | -0.001 |
| A: all films, no budget | Linear regression | 0.759 | 5.7 | 0.518 |
| A: all films, no budget | Random forest | 0.666 | 4.6 | 0.611 |
| A: all films, no budget | Gradient boosting | 0.645 | 4.4 | 0.639 |
| B: budget subset, without budget | Gradient boosting | 0.590 | 3.9 | 0.677 |
| B: budget subset, with budget | Gradient boosting | 0.518 | 3.3 | 0.739 |

Full results for setup B:

| Setup | Model | MAE (log10) | Typical miss factor | R2 |
|---|---|---|---|---|
| B: without budget | Linear regression | 0.706 | 5.1 | 0.577 |
| B: without budget | Random forest | 0.621 | 4.2 | 0.648 |
| B: with budget | Linear regression | 0.599 | 4.0 | 0.677 |
| B: with budget | Random forest | 0.552 | 3.6 | 0.715 |

![Typical error by model](images/bo_model_comparison.png)

Gradient boosting was best in every setup, followed by random forest and then linear regression. Adding budget helped clearly: on the same 1,128 test films the typical miss fell from 3.9 to 3.3. Setups A and B should not be compared directly, because films with a budget on record are a more mainstream group than the full sample.

![Predicted against actual gross](images/bo_predicted_vs_actual.png)

Predictions follow the diagonal, but the cloud is flatter than the line. Low grossing films tend to be predicted too high and the biggest hits too low, which is typical of a model that pulls estimates toward the average.

## What drives the predictions

I measured permutation importance on the test films: shuffle one input and see how much the error grows.

![Feature importance](images/bo_feature_importance.png)

The top inputs were the number of plot keywords (0.130), runtime (0.070), an unrated certificate (0.063), a missing "frightening scenes" parental guide entry (0.057), a US country of origin (0.051), cast size (0.050), a PG-13 certificate (0.032), release year (0.021) and English language (0.021).

Several of these describe how visible a film is, not what the film is like. A missing parental guide entry mostly marks small films, an unrated certificate usually marks smaller releases, and keyword and cast counts are higher for films that have received more attention on IMDb. To measure this, I removed groups of inputs and retrained:

| Version | MAE (log10) | Typical miss factor | R2 |
|---|---|---|---|
| Full model | 0.645 | 4.4 | 0.639 |
| Without keyword count and cast size | 0.678 | 4.8 | 0.600 |
| Stricter: also without all missing record flags (parental guide and certificate) | 0.685 | 4.9 | 0.594 |

The model loses about 6% in average error but keeps most of its skill, so it is not simply reading attention markers. Runtime, market (US and English), certificate, genre and year carry real signal.

## Limitations

* **Mainstream against obscure.** A large part of the skill comes from separating mainstream releases from small ones. The model should not be read as an understanding of what makes a film earn money.
* **No inflation adjustment.** Gross is in nominal dollars, so a 2019 film and a 2000 film are compared directly. Release year is an input and absorbs part of this.
* **The sample is the top 1,000 films per year by US gross**, so results may not apply to films outside that group.
* **Only US dollar films from 2000 to 2019** are included, and 98 films with gross under 1,000 dollars were dropped by judgment. A stricter cutoff would change the sample.
* **The budget comparison uses a smaller, more mainstream subset** of 5,636 films.
* **A single random split with default model settings.** Results would vary a little with another split, and the models were not tuned.
* Predictions are best read as "within a factor of about 4", not as accurate forecasts for an individual film.

## Possible next steps

* Adjust gross for inflation and rerun.
* Predict return on budget for the films that have one.
* Tune the gradient boosting model, and repeat the split several times to measure how much the results move.
* Test whether people credits (directors and cast) add skill without leaking information.

## How to reproduce

1. Download the zip from the Kaggle link in the Data section and extract it into a folder named `movies_data`.
2. Run the notebook from top to bottom. All random steps use `random_state=42`.
3. The final model is saved as `boxoffice_model.joblib`, and the list of its 99 input columns as `boxoffice_model_columns.joblib`. New data must be prepared with the same columns in the same order before calling the model. The target is a base 10 logarithm, so predictions must be converted with 10 raised to the prediction to get dollars.

## Tools

Python, pandas, NumPy, scikit-learn, matplotlib, joblib
