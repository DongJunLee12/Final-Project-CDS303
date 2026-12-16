# Final Project 3: Clustering, Classification & SHAP

**Team:** DongHyeok Kim, DongJun Lee

**Notebook:** [Project3.ipynb](Project3.ipynb) | **Data:** [data/](data/) | **Earlier reports:** [README (Project 1)](README.md), [Project2.md](Project2.md)

## 1. Research question and intended audience

**Research question.** Among New York City Airbnb listings that were bookable in September 2026, how do listings differ in the way they operate (price, minimum stay, review activity, host portfolio size, availability), and are these differences related to the economic and housing conditions of the neighborhoods where the listings are located?

The question has two parts, and each part is answered by a different stage of the analysis.

| Part of the question | Stage that answers it |
|---|---|
| How do listings differ in the way they operate? | PCA and clustering on six listing variables (sections 3 and 4) |
| Are these differences related to neighborhood conditions? | Classification of the clusters from eight neighborhood variables, explained with SHAP (sections 5 and 6) |

**Audience.** Guests and hosts who use Airbnb, and tenant advocacy offices such as the NYC Mayor's Office to Protect Tenants. The audience and its needs are described in [Project2.md, section 1](Project2.md).

## 2. Summary of data integration and PCA

**Data.** We use `data/listings_merged.csv` from Project 2: 19,331 Airbnb listings in 195 Neighborhood Tabulation Areas (NTAs). Each row is one listing with a price, together with eight ACS 2020-2024 values of the NTA that contains it. The integration steps are in [Project2.md, section 2](Project2.md).


**What changed after the Project 2 feedback.** The instructor gave two comments: transform the highly skewed variables before PCA and clustering, and use the Airbnb operation variables for clustering and the neighborhood variables for classification. We changed the analysis as follows.

| | Project 2 | Project 3 |
|---|---|---|
| PCA inputs | 14 variables (6 listing + 8 neighborhood) | 6 listing variables |
| Skewed variables | not transformed | `log(1 + x)` |
| Components retained | 7 (84.6%) | 4 (90.6%) |
| Neighborhood variables | inside the PCA | classification inputs only |

**Why only the six listing variables.** We want the clusters to describe how a listing operates. If neighborhood variables also built the clusters, predicting the clusters from neighborhood variables would be circular, and we could not test the second part of the research question.

**Why the log transform.** `price`, `minimum_nights`, `number_of_reviews`, `reviews_per_month` and `calculated_host_listings_count` are strongly right-skewed (for example, the median price is $183 and the maximum is $31,538). Standardization changes the scale but leaves extreme values extreme. We applied `log(1 + x)`, which also handles zeros. `availability_365` is bounded between 0 and 365 and was not transformed. All six variables were then standardized.

**PCA results.**

| Component | Explained variance | Cumulative | Strongest loadings | Interpretation |
|---|---|---|---|---|
| PC1 | 39.4% | 39.4% | reviews per month (0.60), number of reviews (0.54), minimum nights (-0.48) | Review activity versus long minimum stay |
| PC2 | 22.7% | 62.1% | price (0.69), host listings (0.48), minimum nights (-0.41) | Price and host portfolio size |
| PC3 | 16.0% | 78.0% | availability (0.93) | Days available per year |
| PC4 | 12.5% | 90.6% | host listings (0.77), price (-0.43) | Host portfolio size versus price |

![Scree plot](p3_scree.png)

![PCA loadings](p3_loadings.png)

**Components retained: 4.** We keep components until the cumulative explained variance reaches 80%. Three components reach 78.0% and four reach 90.6%. The 80% threshold is a common rule of thumb and not a strict rule; a 90% threshold would also give four components.

## 3. Clustering methodology and evaluation

**Clustering inputs.** The scores of the four retained principal components (19,331 rows, 4 columns). We cluster on the component scores and not on the six original variables because the two review variables are strongly correlated; in the original space review activity would be counted twice in every distance. The four components keep 90.6% of the variance.

**Algorithm.** K-means (`KMeans`, `random_state=2000`, other settings at the scikit-learn defaults). The inputs are continuous, standardized and uncorrelated, so Euclidean distance is meaningful. K-means runs quickly on 19,331 listings, and each cluster can be summarized by a typical profile, which is what our audience needs. We did not compare it with hierarchical or density-based clustering.

**Number of clusters.** We compared k = 2 to 8.

| k | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| Silhouette | 0.333 | 0.301 | **0.289** | 0.260 | 0.298 | 0.298 | 0.269 |

![Silhouette scores](p3_silhouette.png)

The silhouette score is highest at k = 2, but we did not choose k from this metric alone.

- **k = 2** only separates short stays from long stays. This repeats what `minimum_nights` already shows (a median of 1 night against 30 nights).
- **k = 3** adds a group of listings from hosts with many listings.
- **k = 4** also splits the long-stay listings by availability: about 119 days a year against 340.

Going from three to four clusters lowers the silhouette only from 0.301 to 0.289, and it adds a distinction that matters later: the two long-stay groups behave very differently in the classification stage (section 5). k = 6 has a slightly higher silhouette (0.298) than k = 4; we preferred a smaller number of types that can each be described clearly, and we did not profile the six-cluster solution. The SSE curve ([p3_sse.png](p3_sse.png)) decreases for every k and shows no clear elbow, so we report it only for reference.

A silhouette of 0.289 means the clusters overlap. We treat them as useful descriptive types, not as sharply separated groups.

**Cluster sizes.**

| Cluster | Name | Listings | Share |
|---|---|---|---|
| 1 | Short-stay, high-turnover | 4,124 | 21.3% |
| 2 | Occasional long-stay | 4,043 | 20.9% |
| 3 | Year-round long-stay | 7,363 | 38.1% |
| 4 | Multi-listing commercial | 3,801 | 19.7% |

![Clusters on PC1 and PC2](p3_clusters_pc1_pc2.png)

Clusters 2 and 3 overlap in this plot because they differ on PC3 (availability), which the plot does not show.

## 4. Cluster profiles and interpretation

**Median of the original variables by cluster.**

| Cluster | Price | Min. nights | Reviews | Reviews / month | Host listings | Days available |
|---|---|---|---|---|---|---|
| 1 Short-stay, high-turnover | $301 | **1** | **88** | **2.42** | 2 | 261 |
| 2 Occasional long-stay | $123 | 30 | 9 | 0.23 | 2 | **119** |
| 3 Year-round long-stay | $132 | 30 | 2 | 0.10 | 2 | **340** |
| 4 Multi-listing commercial | $353 | 30 | 1 | 0.02 | **76** | 301 |

![Box plots by cluster](p3_boxplots.png)

**Variables not used for clustering (share within each cluster).**

| Cluster | In Manhattan | In Brooklyn | Private room | Entire home | Hotel room |
|---|---|---|---|---|---|
| 1 | 42.8% | 35.1% | 60.5% | 37.6% | 1.1% |
| 2 | 32.4% | 42.0% | 46.8% | 52.4% | 0.1% |
| 3 | 30.6% | 40.7% | 47.1% | 51.6% | 0.0% |
| 4 | 89.2% | 5.4% | 21.6% | 68.4% | 10.0% |

Borough and room type were not clustering inputs, but they still differ by cluster. This supports the view that the clusters are different kinds of listings and not only an artifact of the six input variables.

**Cluster 1: Short-stay, high-turnover.** A one-night minimum and a median of 88 reviews, about 2.4 a month. Guests change often. It is the only cluster where most listings are private rooms (60.5%).

**Cluster 2: Occasional long-stay.** A 30-night minimum, a low price ($123) and only about 119 days available per year. These look like homes that are offered for part of the year.

**Cluster 3: Year-round long-stay.** Almost the same price and minimum stay as cluster 2, but available about 340 days a year. It is the largest cluster (38.1%). Clusters 2 and 3 differ in one variable only, availability.

**Cluster 4: Multi-listing commercial.** The median host has 76 listings, against 2 in every other cluster. The price is the highest ($353), 89.2% of the listings are in Manhattan, and 10.0% are hotel rooms. This is an operator, not an individual host.

**Interesting patterns.**

- Three of the four clusters have a median minimum stay of exactly 30 nights. This is consistent with New York City rules: an entire home cannot be rented for fewer than 30 days, and the host must be present during shorter stays (NYC Mayor's Office of Special Enforcement, https://www.nyc.gov/site/specialenforcement). The same rule fits the high share of private rooms in the short-stay cluster.
- Commercial listings are available about 301 days a year and have the highest price, but a median of only 1 review. Our data cannot tell whether they are booked rarely, booked for long stays that produce few reviews, or booked outside the platform.
- The short-stay cluster is mostly private rooms, yet its median nightly price ($301) is more than twice that of the long-stay clusters ($123 and $132), which are mostly entire homes.

## 5. Classification methodology and performance

**Purpose** Clustering answered the first part of the research question. To answer the second part, we test whether neighborhood conditions alone can identify the listing type.

**Target.** The four cluster labels from section 3.

**Inputs.** The eight neighborhood variables: `poverty_pct`, `unemployment_pct`, `transit_commute_pct`, `median_hh_income`, `owner_occupied_pct`, `crowding_pct`, `rent_burden_pct`, `median_gross_rent`. No cluster label, identifier, or clustering input is used.

**Model.** Random forest (`RandomForestClassifier`, 200 trees, `random_state=2000`). Our goal in this stage is not only to predict the cluster but to explain which neighborhood conditions are related to each listing type. We chose a random forest for three reasons: `shap.TreeExplainer` computes SHAP values for tree models directly, which is what the explanation stage needs; it can capture non-linear relations and interactions between neighborhood variables; and the inputs are in dollars and percentages, and a tree model needs no scaling. We did not tune hyperparameters or compare it with an ANN.

**Training.** 70% training and 30% test (5,800 test listings), stratified by cluster so that the test set keeps the cluster shares, `random_state=2000`. No other preprocessing was applied to the inputs.

**Why recall, and why we added precision and F1.** In the presentation we reported recall for each cluster. We chose recall because our question is which listing types neighborhood conditions can identify, and recall answers this directly: "of the listings that truly belong to this type, how many does the model find?". Overall accuracy cannot show this, because it is dominated by the largest cluster and hides differences between types. Following the feedback on our presentation, we add precision and F1 in this report, because recall alone can be misleading: a model that predicts one type very often will have high recall for it. Precision answers "when the model predicts this type, how often is it right?", and F1 combines the two. The conclusion is the same as in the presentation.



**Results (test set).**

| Cluster | Precision | Recall | F1 | Test listings |
|---|---|---|---|---|
| 1 Short-stay, high-turnover | 0.370 | 0.108 | 0.168 | 1,237 |
| 2 Occasional long-stay | 0.350 | 0.058 | 0.099 | 1,213 |
| 3 Year-round long-stay | 0.490 | 0.781 | 0.602 | 2,209 |
| 4 Multi-listing commercial | 0.503 | 0.755 | 0.604 | 1,141 |

Accuracy: 0.481. Always predicting the largest cluster would give 0.381.

**Confusion matrix (rows: actual, columns: predicted).**

| | Pred. 1 | Pred. 2 | Pred. 3 | Pred. 4 |
|---|---|---|---|---|
| Actual 1 | **134** | 31 | 733 | 339 |
| Actual 2 | 64 | **70** | 903 | 176 |
| Actual 3 | 76 | 71 | **1,725** | 337 |
| Actual 4 | 88 | 28 | 163 | **862** |

**Interpretation.**

An interesting observation from our classification results is that the Random Forest model tends to predict listings as Cluster 3 (Year-round long-stay) more frequently than their actual distribution. Although Cluster 3 represents 38.1% of the dataset, the model predicted 60.8% of test listings as belonging to this cluster. This suggests that when neighborhood characteristics do not provide enough information to distinguish between listing types, the model frequently classifies them as year-round long-stay listings.

Furthermore, our model achieved 48.1% accuracy, compared with 38.1% accuracy from a baseline model that always predicts the largest cluster. Although this is an improvement, the relatively low performance for Clusters 1 and 2 indicates that neighborhood economic conditions alone cannot sufficiently explain every type of Airbnb listing behavior.

These findings suggest that neighborhood characteristics are more useful for identifying certain listing types than others. In particular, commercial and year-round long-stay listings show stronger relationships with neighborhood conditions. Short-stay and occasional long-stay listings may depend more on factors that our data does not include, such as individual host decisions and property characteristics; we did not test this.

Two further points:

- The commercial cluster is the clearest case. It is not the largest cluster (19.7%), yet the model finds 75.5% of its listings.
- The two long-stay clusters look alike in price, minimum stay, borough and room type, but only the year-round one is identified from neighborhood variables. Splitting them (k = 4) made this visible.

**Reference model.** A second random forest with the six listing variables as inputs reaches an accuracy of 0.974. This is expected, because the clusters were built from these variables. We report it only as an upper bound and do not interpret it as evidence that the clusters are meaningful.

## 6. SHAP analysis and interpretation

SHAP values were computed with `shap.TreeExplainer` for the neighborhood model on the test set.

### A. Global feature importance

![Global SHAP importance](p3_shap_global.png)

| Variable | mean \|SHAP\| |
|---|---|
| `median_gross_rent` | 0.0290 |
| `unemployment_pct` | 0.0244 |
| `crowding_pct` | 0.0221 |
| `rent_burden_pct` | 0.0205 |
| `median_hh_income` | 0.0170 |
| `poverty_pct` | 0.0138 |
| `transit_commute_pct` | 0.0119 |
| `owner_occupied_pct` | 0.0103 |

Median gross rent has the largest average effect on the predictions, followed by unemployment and crowding. All values are small, which matches the modest accuracy: neighborhood variables carry only part of the information about listing type. This plot shows the size of each effect and not its direction.

### B. Cluster-specific feature importance

In each plot a point is one test listing. Red means a high value of the variable, and a point on the right pushes the prediction toward that cluster.

**Cluster 4: Multi-listing commercial**

![SHAP cluster 4](p3_shap_cluster4.png)

High median rent and high household income push the prediction toward this cluster, and so do low unemployment and low crowding. The model associates commercial listings with expensive, high-income neighborhoods.

**Cluster 3: Year-round long-stay**

![SHAP cluster 3](p3_shap_cluster3.png)

The direction is the opposite: lower rent, higher unemployment and higher rent burden push the prediction toward this cluster.

**Cluster 1: Short-stay, high-turnover**

![SHAP cluster 1](p3_shap_cluster1.png)

**Cluster 2: Occasional long-stay**

![SHAP cluster 2](p3_shap_cluster2.png)

For clusters 1 and 2 the red and blue points are mostly mixed around zero. Rent ranks first for cluster 1 without a clear direction. Crowding ranks first for cluster 2 and shows a weak pattern (low crowding pushes the prediction away from the cluster), but the SHAP values are small. The clusters do not share one set of influential variables: rent leads for clusters 1, 3 and 4, while crowding leads only for cluster 2.

### C. Comparison with the cluster profiles

- **Consistent.** In section 4, 89.2% of commercial listings are in Manhattan. SHAP describes the same pattern in terms of neighborhood conditions: high rent, high income and low unemployment.
- **Not obvious from the descriptive statistics.** Clusters 2 and 3 have almost the same borough and room-type shares (32.4% and 30.6% in Manhattan; 46.8% and 47.1% private rooms). The descriptive tables would suggest that they are found in the same kinds of places. SHAP shows a direction for cluster 3 (lower rent, higher unemployment) and none for cluster 2.
- **Important for some clusters only.** Median rent separates clusters 3 and 4 in opposite directions, but does not help to identify clusters 1 and 2.

SHAP explains the predictions of our model. It does not show that neighborhood conditions cause a listing type, or that commercial listings change rents.

## 7. Key findings and practical implications

**Key findings.**

1. NYC Airbnb listings with a price fall into four operating types: short-stay high-turnover, occasional long-stay, year-round long-stay, and multi-listing commercial.
2. Neighborhood conditions identify two of the four types (F1 about 0.60) and not the other two (F1 0.17 and 0.10). Commercial listings are associated with high-rent, high-income neighborhoods, and year-round long stays with lower-rent, higher-unemployment neighborhoods.
3. Short-stay and occasional long-stay listings are found across all kinds of neighborhoods. For them, the neighborhood says little about how a listing operates.

**Research question.** The first part is answered by the four types and their profiles. The second part is answered partly: operating differences are related to neighborhood conditions for two types, and the relation is moderate even there (precision about 0.50). The analysis shows association only.

**Practical implications.**

- *Tenant advocacy office* The commercial type can be located from neighborhood data: 89.2% of these listings are in Manhattan, in neighborhoods with high rent and high income. An office could count cluster 4 listings per NTA from our labeled data and compare the count with `rent_burden_pct` to decide where to look first. Our results suggest that commercial listings concentrate in expensive neighborhoods and not in neighborhoods with high unemployment, so this comparison should be made directly before assuming that the two overlap.
- *Hosts.* A host can compare a listing with its own type instead of the citywide average. For example, a year-round listing with a 30-night minimum can be compared with the cluster 3 median price of $132, not with the overall median of $183.
- *Guests.* A guest who wants a stay shorter than 30 nights is mostly choosing among cluster 1 listings, which are mainly private rooms (60.5%) with a median price of $301.

## 8. Limitations & Future Improvements

**Limited Neighborhood-Level Data**
- Limitation: Only 195 neighborhood-level values were available. Listings within the same neighborhood share identical economic and housing inputs, making it difficult for the model to distinguish listing types within the same area.
- Future improvement: Incorporate more detailed geographic data, such as census tract or block-level information, to capture differences between listings in the same neighborhood.

**Different Data Collection Periods**
- Limitation: Airbnb listings are from September 2026, while neighborhood economic estimates cover 2020–2024.
- Future improvement: Use neighborhood statistics from more recent periods and combine multiple years of Airbnb data to examine how listing behavior changes alongside neighborhood conditions.

**Association Does Not Mean Causation**
- Limitation: SHAP explains which variables influence the model's predictions, but it cannot establish that neighborhood conditions cause certain Airbnb listing types to appear.
- Future improvement: Include longitudinal data and additional statistical analysis to investigate how changes in neighborhood rent, income, and unemployment relate to changes in Airbnb listing patterns over time.

**Missing Listing Prices**
- Limitation: Approximately 35% of the original listings were excluded because they did not have price information. Therefore, our findings only represent listings with available prices.
- Future improvement: Investigate why prices are missing and consider carefully validated imputation methods or sensitivity analyses to determine whether including these listings changes the clustering results.
