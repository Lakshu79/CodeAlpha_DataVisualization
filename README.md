# CodeAlpha_DataVisualization
# Data Visualization 

## Objective
Transform the cleaned Titanic passenger data into clear charts that tell a story about who survived and why.

## Dataset
- **Source:** Titanic passenger data, loaded with `seaborn.load_dataset("titanic")` (no download needed)
- **Size:** 891 rows, with a 38.4% overall survival rate
- **Cleaning:**
  - Dropped `deck` (too sparse)
  - Filled missing `age` with the median age of each sex
  - Filled missing `embarked` and `embark_town` with the most common value
  - Kept all 891 rows
- **Added columns:** `family_size` (siblings/spouses + parents/children + 1) and `status` (Survived / Did not survive)

## Charts

| # | Chart | Type | Key insight |
|---|---|---|---|
| 1 | Overall outcome | Pie | Only about 4 in 10 passengers survived (38.4%) |
| 2 | Survival by sex | Bar | Women survived at 74.2% and men at 18.9% |
| 3 | Survival by class | Bar | 1st class 63.0%, 2nd class 47.3%, 3rd class 24.2% |
| 4 | Age distribution by outcome | Histogram + KDE | Young children had the best odds; passengers in their 20s and 30s made up most deaths |
| 5 | Fare by class | Boxplot (log scale) | Fares rose sharply with class and are heavily right-skewed |
| 6 | Class and sex together | Heatmap | Women in 1st and 2nd class survived at 96.8% and 92.1%; men in 3rd class at only 13.5% |
| 7 | Survival by family size | Bar | Groups of 2 to 4 survived at 55% to 72%; solo travellers at about 30%; groups of 5 or more did much worse |
| 8 | Survival by port | Bar | Cherbourg 55.4%, Queenstown 39.0%, Southampton 33.9% |
| 9 | Correlation matrix | Heatmap | `pclass` (-0.34) and `fare` (+0.26) have the strongest links to survival |

## Data Story
Survival was not random. Sex, ticket class, age, family size and port of boarding all shaped a passenger's chances.

| Question | Answer from the charts |
|---|---|
| Who survived most? | Women, first-class passengers, and young children |
| Who survived least? | Men, third-class passengers, and adults in their 20s and 30s |
| Did money matter? | Yes. Higher class and higher fares meant better odds |
| Did family matter? | Yes. Small groups did better than solo travellers and very large families |
| Did the port matter? | Only indirectly. Cherbourg had more first-class passengers |

**Takeaway:** In an emergency, survival depends on access and priority, not chance. Evacuation planning should make sure the most vulnerable groups are not left to the end.

## Limitations
- The tall spike near age 28 in the age chart comes from filling missing ages with the median, so the exact height of that bar is not real data.
- Some family sizes (7, 8 and 11) have very few passengers, so their rates are unreliable.
- The charts show relationships, not causes.

## Files
- `visualization.ipynb`: the full notebook with charts and insights
- `README.md`: this summary

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Google Colab
