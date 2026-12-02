# Airbnb Pricing Drivers in Singapore: A Multiple Linear Regression Analysis in R

A Business Analytics group assignment that uses R to find out which factors significantly influence Airbnb nightly listing prices in Singapore. The work covers data cleaning, feature engineering, exploratory data analysis, non-parametric hypothesis tests and a multiple linear regression with diagnostics.

## Business Problem

Hosts often struggle to set competitive, profitable prices. Property features, host reputation, reviews, booking policies and location may all matter, but their relative importance is unclear.

**Main question:** Which factors significantly influence Airbnb listing prices?

Supporting questions:

1. Which property characteristics (room type, bedrooms, bathrooms, accommodates, etc.) significantly influence price?
2. Which host characteristics (Superhost status, response rate, identity verification, etc.) significantly influence price?
3. Do customer reviews and ratings significantly affect price?
4. Does location significantly influence price?
5. What insights and recommendations can be drawn from the final regression model to support pricing strategy?

## Dataset

- **Source:** [Inside Airbnb](https://beta.insideairbnb.com/get-the-data/), Singapore `listings.csv` (accessed 15 Jul 2026)
- **Raw size:** 3,447 listings x 75 variables (numeric, categorical, logical, date and free-text fields)
- **Loading:** the notebook reads the CSV directly from a GitHub raw URL (`flydevilz/airbnb-dynamic-pricing-analysis`, `dataset/listings.csv`), so no manual download is needed. A copy is also on [Google Drive](https://drive.google.com/file/d/1NN2zQVUG9LGmyIfNMTL_2ew1ZPae81--/view?usp=drive_link).

## Repository Contents

| File | Description |
| --- | --- |
| `BA_Using_R_Group_Assignment.ipynb` | Full analysis notebook (R kernel): cleaning, EDA, tests, regression, conclusions |
| `README.md` | This file |

## Methodology

### 1. Data cleaning and feature engineering
- Checked duplicates (none found) and missing values by variable.
- Dropped listings with missing `price`, the response variable (791 rows), which left **2,656 listings**. Converted `price` from text (e.g. `$1,200`) to numeric.
- Kept the extreme SGD 12,800 listing, as there was no evidence it was a data-entry error.
- Treated missing review scores as structural: listings with no reviews have no scores.
- Engineered features:
  - `bathroom_type` (Private / Shared / Standard / Unknown, with half-baths merged into Standard)
  - `amenity_count`, plus binary `has_pool`, `has_workspace` and `has_parking` parsed from the amenities text
  - `host_experience_years` from host-since dates
  - a simplified `property_type` grouping
- Converted percentage strings to numeric, handled host response time as an ordered factor, and median-imputed selected variables.
- Removed identifiers, URLs, free-text fields and duplicate min/max-night variables.

### 2. Exploratory data analysis
Price distribution, then price against property characteristics, host characteristics, customer reviews and neighbourhood. Pearson correlations between numeric variables showed generally weak-to-moderate links with price. `accommodates` had the strongest positive correlation (r = 0.339) and host acceptance rate the strongest negative (r = -0.258).

### 3. Inferential statistics
Prices are heavily right-skewed, so non-parametric tests were used:
- **Mann-Whitney U** (with effect sizes): Superhost, instant bookable, identity verified, pool, workspace, parking.
- **Kruskal-Wallis** (with Dunn post-hoc tests): room type, property type, bathroom type, host response time, neighbourhood.

### 4. Multiple linear regression
- **Model 1 and 2:** initial models with all candidate predictors.
- **Refinement:** removed `review_scores_rating` and `reviews_per_month` (1,291 missing values each, and not significant), `amenity_count` (not significant, p = 0.886) and `host_response_rate` (high adjusted GVIF of 5.74).
- **Final model (`model3`):** price regressed on room type, property type, accommodates, bedrooms, bathroom type, pool, workspace, parking, instant bookable, Superhost, host acceptance rate, host response time, host experience, number of reviews and neighbourhood.
- **Fit:** n = 2,191, F = 25.02 (p < 0.001), **adjusted R² = 0.405**. All adjusted GVIF values were below 5.
- **Diagnostics:** residual plots (linearity), Shapiro-Wilk (normality), Breusch-Pagan (homoscedasticity), Durbin-Watson (independence) and Cook's distance (influential points). There were minor departures from normality and constant variance, driven by high-priced listings. The assumptions were judged reasonably satisfied.

## Key Findings

| Area | Finding (holding other variables constant) |
| --- | --- |
| **Property** | Each extra guest accommodated adds about SGD 48 per night and each extra bedroom about SGD 69. Hotel/Serviced Apartments carry a premium of about SGD 106, while Houses/Homes/Villas are about SGD 68 lower. Pool (~SGD 60) and parking (~SGD 36) command premiums. Workspace is only marginally significant (p = 0.068). |
| **Host** | Superhosts charge about SGD 92 more. Each extra year of hosting experience adds about SGD 10. Each +1 point of acceptance rate is associated with about SGD 1.90 lower price. |
| **Reviews** | Limited effect. Only `number_of_reviews` remained in the model, with a small negative coefficient (about SGD -0.37 per review, p = 0.011). |
| **Location** | Strong effect. Premiums vs. the reference neighbourhood include Southern Islands (~SGD 1,146), Marina South (~SGD 538), Orchard (~SGD 397) and Rochor (~SGD 269). |

### Recommendations
- Invest in capacity and premium amenities (pool, parking, workspace).
- Aim for Superhost status and build hosting experience.
- Price by neighbourhood rather than uniformly. Hosts outside premium areas should differentiate on amenities and service.
- Airbnb could feed these significant predictors into its dynamic pricing tools.

> Coefficients above are rounded. Exact estimates are in the `summary(model3)` output in the notebook.

## How to Run

**Requirements:** R (4.x recommended), Jupyter with the [IRkernel](https://irkernel.github.io/), and an internet connection to fetch the dataset.

R packages: `tidyverse` (includes `ggplot2`, `dplyr`, `readr`, `stringr`, `tidyr`), `corrplot`, `effsize`, `dunn.test`, `car`, `lmtest`.

```r
install.packages(c("tidyverse", "corrplot", "effsize", "dunn.test", "car", "lmtest"))
```

Then open the notebook and run all cells top to bottom:

```bash
jupyter notebook BA_Using_R_Group_Assignment.ipynb
```

Make sure the **R** kernel is selected. The notebook also runs in RStudio or Posit Cloud after converting it or copying the code cells.

## Limitations

- The analysis is a single Singapore snapshot (scraped July 2026), so findings may not generalise to other markets or periods.
- Listings without a price were dropped, and the final model uses 2,191 of 3,447 listings after handling missing predictors, so results may be biased toward listings that report more information.
- Price is right-skewed and no log transformation was applied. Some coefficients, especially for sparse neighbourhoods, are large and driven by few listings.
- Results show association, not causation.


## Data Credit

Listing data comes from [Inside Airbnb](https://insideairbnb.com/), an independent, non-commercial project, and is used here for academic purposes.
