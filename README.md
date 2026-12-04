# Sweet or Savory? Are Desserts Rated Higher Than Main Dishes?

**By Karsten Lowe**

---

## Introduction

Is a brownie easier to love than a pot roast? Desserts are treats, so people might rate them generously. On the other hand, baking is precise and unforgiving: a cake that doesn't rise is a disaster, while a stew that's a little off is still dinner. This project uses recipes and reviews from [food.com](https://www.food.com) to answer one question:

**Are desserts rated higher than main dishes?**

This matters to anyone choosing a recipe from star ratings. If ratings mean different things for different kinds of food, a 4.5-star dessert and a 4.5-star main dish aren't directly comparable.

The data comes in two parts:

- **Recipes:** 83,782 recipes posted since 2008, with cook time, tags, nutrition, steps, and ingredients.
- **Reviews:** 731,927 reviews, each a user's 1–5 star rating and comment on a recipe.

The columns most relevant to this question:

| Column | Description |
|---|---|
| `tags` | food.com tags for the recipe. `desserts` and `main-dish` identify the two groups |
| `rating` | The 1–5 star rating a user gave in a review |
| `avg_rating` | (created) The mean star rating across all of a recipe's reviews |
| `n_ratings` | (created) The number of star ratings a recipe received |
| `nutrition` | Calories (kcal), plus total fat, sugar, sodium, protein, saturated fat, and carbohydrates as % daily value |
| `minutes` | Minutes to prepare the recipe |
| `n_steps`, `n_ingredients` | Number of steps and number of ingredients |

---

## Data Cleaning and Exploratory Data Analysis

### Cleaning

1. **Merged recipes with reviews.** A left merge keeps every recipe, even ones with no reviews.
2. **Treated ratings of 0 as missing.** food.com ratings run from 1 to 5 stars. A 0 is recorded when someone posts a review without choosing a rating, such as a question or a comment. Counting these as 0 stars would unfairly drag averages down, so they were replaced with missing values. This affected 15,035 reviews.
3. **Computed each recipe's average rating** and number of ratings, and added both to the recipes table. Recipes whose reviews all lack stars have no average, and I left those missing rather than imputing a value. An invented rating would distort the very thing being tested, and filling in the mean would artificially shrink the spread of ratings.
4. **Split `nutrition` into separate columns.** It was stored as text that looks like a list (`"[138.4, 10.0, ...]"`), so it was parsed into seven numeric columns, such as `calories`, `sugar_pdv`, and `protein_pdv`.
5. **Parsed `tags`, `steps`, and `ingredients`** from text into real lists, and converted `submitted` to a date.
6. **Created `course`.** Recipes tagged `desserts` became "dessert" (13,492). Recipes tagged `main-dish` became "main dish" (25,195). The 10 recipes with both tags, and all recipes with neither, became "other". The tags are consistent: every cookie, cake, and pie recipe is also tagged `desserts`. But a recipe whose author added no course tags lands in "other", even if it's clearly a dessert.

A few columns of the cleaned data:

| name | course | minutes | calories | sugar_pdv | protein_pdv | avg_rating | n_ratings |
|:---|:---|---:|---:|---:|---:|---:|---:|
| 1 brownies in the world best ever | dessert | 40 | 138.4 | 50 | 3 | 4 | 1 |
| 1 in canada chocolate chip cookies | other | 45 | 595.1 | 211 | 13 | 5 | 1 |
| 412 broccoli casserole | other | 40 | 194.8 | 6 | 22 | 5 | 4 |
| millionaire pound cake | dessert | 120 | 878.3 | 326 | 20 | 5 | 1 |
| 2000 meatloaf | main dish | 90 | 267.0 | 12 | 29 | 5 | 2 |

### Univariate Analysis

<iframe src="assets/avg-rating-hist.html" width="800" height="450" frameborder="0"></iframe>

Average ratings are heavily skewed toward the top. About 59% of rated recipes have a perfect 5.0, partly because the typical recipe has only one rating. Since almost everything scores high, any difference between desserts and main dishes is likely to be small.

### Bivariate Analysis

<iframe src="assets/stars-by-course-bar.html" width="800" height="450" frameborder="0"></iframe>

Looking at individual reviews, desserts get about **twice as many 1-star reviews** as main dishes (2.6% vs. 1.2%) and slightly more 5-star reviews. Main dishes get more 4-star reviews. Desserts seem to be love-it-or-hate-it.

<iframe src="assets/sugar-by-course-box.html" width="800" height="450" frameborder="0"></iframe>

Nutritionally, the two courses barely overlap. The middle half of desserts has 45–164% of a day's sugar per serving, compared with 8–35% for main dishes.

### Interesting Aggregates

| | dessert | main dish |
|:---|---:|---:|
| Recipes | 13,492 | 25,195 |
| Mean of average rating | 4.582 | 4.590 |
| Median of average rating | 5.000 | 5.000 |
| SD of average rating | 0.751 | 0.636 |
| Share with a perfect 5.0 | 0.585 | 0.531 |
| Share below 4 stars | 0.087 | 0.067 |
| Median calories | 287.2 | 422.1 |
| Median sugar (% DV) | 93 | 18 |
| Median protein (% DV) | 8 | 54 |

The average ratings are nearly identical. The difference is in the **spread**: desserts more often get a perfect score *and* more often fall below 4 stars.

---

## Assessment of Missingness

### NMAR Analysis

I believe the review-level **`rating`** column is likely **NMAR** (Not Missing At Random). On food.com you can post a review without choosing any stars, and 15,035 reviews do. Whether someone leaves stars plausibly depends on the rating they *would* have given. People who haven't cooked the recipe yet ("can I swap the butter for oil?") have no honest rating to give. People who were disappointed may avoid posting a low score out of politeness and just describe what they'd change. In both cases, the missingness depends on the missing value itself rather than on any column we can observe.

To make it **MAR**, I'd want an **"I made this" flag** on each review, or a **sentiment score** for the review text. If those observed columns explained which reviews skip the stars, the missingness would be MAR. The review text is already in the data, so sentiment analysis is the most realistic path.

### Missingness Dependency

Next I tested the recipe-level **`avg_rating`**. It's missing for **2,609 recipes** (about 3%) whose reviews all lack a star rating. For each column below I ran a permutation test with the **absolute difference in means** as the statistic (1,000 shuffles, significance level 0.05). The null hypothesis is that the column's distribution is the same for recipes with and without an `avg_rating`.

**Number of steps (`n_steps`): missingness depends on it.** Unrated recipes average **11.55 steps**, compared with **10.06** for rated recipes. None of the 1,000 shuffles came close to the observed difference of 1.49 steps (**p ≈ 0.000**), so I reject the null. One plausible reason is that longer, more involved recipes get cooked by fewer people, so they collect fewer reviews, and a recipe with only one or two reviews is more likely to have none with stars.

<iframe src="assets/missing-nsteps-hist.html" width="800" height="450" frameborder="0"></iframe>

<iframe src="assets/missing-nsteps-perm.html" width="800" height="450" frameborder="0"></iframe>

**Sodium (`sodium_pdv`): missingness does not depend on it.** Rated and unrated recipes have almost the same sodium: means of 28.95% vs. 28.60% of a day's value, with a median of 14% in both groups. The observed difference of 0.35 is typical of random shuffles (**p ≈ 0.85**), so I fail to reject the null. A KS test, which compares the full distributions and isn't swayed by a few extremely salty recipes, agrees (p ≈ 0.12).

<iframe src="assets/missing-sodium-perm.html" width="800" height="450" frameborder="0"></iframe>

So `avg_rating`'s missingness is **MAR** (missing at random) with respect to `n_steps`, not MCAR: whether a recipe has a rating is related to its length, which we can observe. That matters for the hypothesis test below, which drops unrated recipes, so long recipes are slightly under-represented there.

This doesn't contradict the NMAR argument above, which is about a different column: the review-level `rating`, not the recipe-level `avg_rating`. Permutation tests on observed columns can reveal MAR-style dependence, but they can't confirm or rule out NMAR, because the values that would reveal it are exactly the ones that are missing.

---

## Hypothesis Testing

- **Null hypothesis:** Desserts and main dishes have the same distribution of average ratings. Any observed difference is due to random chance.
- **Alternative hypothesis:** Desserts have higher average ratings than main dishes.
- **Test statistic:** The mean average rating of desserts minus that of main dishes. The question asks whether desserts are rated *higher*, so the test is one-sided: large positive values support the alternative.
- **Significance level:** 0.05.

A permutation test fits this question: if the null is true, the "dessert" and "main dish" labels are arbitrary, so shuffling them shows how much the difference varies by chance alone. The 1,361 desserts and main dishes with no star rating (out of 38,687) have no average to compare, so they are left out rather than imputed. I shuffled the labels 10,000 times across the remaining 37,326 rated recipes.

<iframe src="assets/permutation-test.html" width="800" height="450" frameborder="0"></iframe>

The observed difference was **−0.008 stars**, so desserts actually average slightly lower. The p-value was about **0.85**, so I **fail to reject the null hypothesis**. The data doesn't provide evidence that desserts are rated higher than main dishes. This doesn't prove the two are rated the same; a difference this small is simply very consistent with chance.

---

## Framing a Prediction Problem

**Can we tell whether a recipe is a dessert or a main dish from its nutrition and structure alone?**

This is a **binary classification** problem. The response variable is `course` (dessert vs. main dish). A model like this could automatically tag recipes whose authors didn't label their course.

- **Metric: F1-score.** Only about 35% of the recipes are desserts. A model that always guessed "main dish" would score about 65% accuracy while being useless. F1 balances precision and recall and can't be inflated by the majority class.
- **Time of prediction:** The model predicts at the moment a recipe is **submitted**. At that point we know its nutrition, cook time, number of steps, and ingredients. We don't use ratings, because those come later, or tags, because the label is built from them.

---

## Baseline Model

The baseline is a **logistic regression** inside a single `sklearn` pipeline. It uses two **quantitative** features, `sugar_pdv` and `protein_pdv`, both standardized. There are no ordinal or nominal features, so no categorical encoding is needed. I trained it on 80% of the recipes and tested it on the other 20%, keeping the share of desserts the same in both.

| Metric (test set) | Score |
|:---|---:|
| F1 | 0.91 |
| Accuracy | 0.93 |
| Precision | 0.88 |
| Recall | 0.94 |

For two features this is a strong baseline, and the train and test scores are almost identical, so it isn't overfitting. Its weak point is precision. Most of its mistakes are honey- or sugar-glazed main dishes, such as BBQ ribs, honey-roasted chicken, and honey walnut shrimp, which have dessert-level sugar.

---

## Final Model

The final model is a **random forest** in a single `sklearn` pipeline. It uses the same train/test split and the same metric (F1) as the baseline.

**Features.** All seven nutrition columns plus `minutes`, `n_steps`, and `n_ingredients`, used as-is, along with four engineered feature groups built inside the pipeline:

- **Sugar-to-carbs ratio** (`sugar_pdv / (carbs_pdv + 1)`). A dessert's carbohydrates come mostly from sugar, while a main dish's come mostly from starch such as pasta, rice, potatoes, or bread. Raw sugar says *how much* sugar a recipe has; this ratio says *where its carbs come from*.
- **Protein per calorie** (`protein_pdv / (calories + 1)`). Main dishes are built around a protein, such as meat, fish, or beans, so much of their energy comes from protein. Dessert calories come from sugar and fat. Dividing by calories also removes portion size.
- **Sodium-to-sugar ratio** (`sodium_pdv / (sugar_pdv + 1)`). Savory cooking is seasoned with salt and salty ingredients like broth, soy sauce, and spice rubs, and sweet cooking with sugar. The ratio puts "savory vs. sweet" on one scale. A honey-glazed main still carries a savory dish's sodium.
- **Ingredient flags** (1/0 for `flour`, `butter`, `chocolate`, `vanilla`, `baking powder`, `baking soda`, `chicken`, `beef`, `onion`, `garlic`). The ingredient list is a direct record of how a dish is made. Nutrition only sees totals, so a honey-glazed chicken looks like a dessert by sugar, but its ingredient list still says *chicken* and *garlic*. In the training data, vanilla appears in 52% of desserts but 0.1% of main dishes, while onion and garlic each appear in over half of main dishes and about 0.1% of desserts.

All of these are known when a recipe is submitted. I skipped log and quantile transforms: a tree only compares values against thresholds, so any transform that keeps the values' order gives exactly the same splits.

**Why a random forest.** Logistic regression's decision boundary is a single straight line (a flat plane, with more features) through feature space: it weighs each feature and adds them up. A decision tree instead splits the space into many small boxes, one for each combination of conditions. That lets it learn rules like *high sugar but contains chicken → main dish*, which logistic regression can't do without hand-built interaction terms. A single deep tree memorizes its training data. A forest averages many trees, each trained on a bootstrap sample with a random subset of features at each split, and that averaging cancels much of the overfitting.

**Hyperparameters.** I tuned four with `GridSearchCV` (5-fold cross-validation on the training set only, scored by F1, 36 combinations): `max_depth` (10, 20, None), `min_samples_leaf` (1, 5, 10), `n_estimators` (100, 200), and `max_features` (`'sqrt'`, 0.5). The best was **`max_depth=None`, `min_samples_leaf=1`, `n_estimators=200`, `max_features='sqrt'`**, with a cross-validated F1 of 0.983. Tuning barely mattered: every combination scored between 0.979 and 0.983. Once the features separate the classes this well, the gains come from feature engineering, not tuning.

**Performance on the same test set:**

| | Baseline | Final |
|:---|---:|---:|
| F1 | 0.910 | **0.986** |
| Precision | 0.878 | **0.983** |
| Recall | 0.943 | **0.988** |
| Accuracy | 0.935 | **0.990** |
| Main dishes called desserts | 352 | **45** |
| Desserts called main dishes | 154 | **33** |

Test-set errors fell from 506 to 78, about 85% fewer, and precision, the baseline's weak spot, improved the most. The two most important features are both engineered ratios: protein per calorie and sodium-to-sugar. The remaining mistakes are mostly hard cases: sweet-glazed mains like BBQ ribs and glazed ham, breakfast-style dishes tagged as main dishes (French toast, porridge), sugar-free desserts, and a few recipes with clearly wrong nutrition data.

---

## Fairness Analysis

Does the final model work equally well for **simple** and **complex** recipes? The ingredient flags are one of its main tools, and a short ingredient list gives them fewer chances to fire, so the model could plausibly be less reliable on simple recipes.

- **Group X:** simple recipes, with at most **10 ingredients** (the training-set median).
- **Group Y:** complex recipes, with **more than 10 ingredients**.
- **Evaluation metric:** **precision**: of the recipes the model calls desserts, what share really are?
- **Null hypothesis:** The model is fair. Its precision is the same for simple and complex recipes, and any difference is due to random chance.
- **Alternative hypothesis:** The model is unfair. Its precision differs between simple and complex recipes.
- **Test statistic:** The absolute difference in precision between the two groups.
- **Significance level:** 0.05.

On the test set, precision is **0.982** for simple recipes and **0.987** for complex ones, an observed difference of **0.0049**. I shuffled the simple/complex labels 5,000 times; about 32% of shuffles produced a difference at least that large, so the **p-value is about 0.32** and I **fail to reject the null hypothesis**.

<iframe src="assets/fairness-perm.html" width="800" height="450" frameborder="0"></iframe>

There's no evidence that the model's precision differs between simple and complex recipes, so by this measure it looks fair. That isn't proof of fairness. I only checked one metric for one way of grouping recipes, and the complex group's precision rests on fewer predicted desserts (765 vs. 1,946), so it's noisier.

---

## Conclusion

Desserts aren't rated higher than main dishes on food.com. Their average ratings are nearly identical (4.58 vs. 4.59 stars), and the small gap is well within what chance produces. What differs is the **spread**: desserts collect more perfect scores *and* more 1-star reviews, so a dessert's rating is less predictable than a main dish's. The two courses themselves, though, are easy to tell apart. From nutrition ratios and a handful of ingredients, a random forest identifies dessert vs. main dish with an F1-score of 0.986 at the moment a recipe is submitted, and it works about equally well on simple and complex recipes.

<small>Header photo by [Caramel](https://unsplash.com/@caramel_works) on [Unsplash](https://unsplash.com/photos/a-table-topped-with-lots-of-plates-of-food-4h9Ffh6aawI).</small>
