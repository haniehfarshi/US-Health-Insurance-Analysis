# US Health Insurance Charges | Python Analysis

Across 1,338 records, average medical charges were **$32,050 for smokers** and **$8,434 for non-smokers**. The difference between those groups was almost ten times the gap between the highest and lowest regional averages.

[Explore the notebook](insurance-analysis.ipynb) · [Download the dataset on Kaggle](https://www.kaggle.com/datasets/teertha/ushealthinsurancedataset)

## Business problem

An insurance reporting team wants to understand why medical charges vary across its portfolio. Which comparisons deserve a closer look? How well does the average represent a typical record?

## Results

### The average hides a wide range of charges

The mean charge was $13,270, while the median was $9,382. Half of the records fell between $4,740 and $16,640. Reporting the median alongside the mean helps readers see how higher charges affect the overall average.

### Smoking status and region

![Pair plot of age, BMI and medical charges by smoking status. Blue represents smokers and orange represents non-smokers.](images/smoking-status-pairplot.webp)

In the bottom-left panel, charges generally rise with age. At similar ages, many of the highest charges fall in the group shown in blue (smokers).

| Group | Records | Mean charges |
|---|---:|---:|
| Smokers | 274 | $32,050 |
| Non-smokers | 1,064 | $8,434 |
| Southeast | 364 | $14,735 |
| Northeast | 324 | $13,406 |
| Northwest | 325 | $12,418 |
| Southwest | 325 | $12,347 |

Smoking status and region are separate breakdowns of the same 1,338 records. Each record contributes once to each breakdown.

The difference in average charges by smoking status was $23,616. The Southeast and Southwest differed by $2,388. These are unadjusted comparisons. Age, BMI and the share of smokers may vary by region, so the regional averages alone cannot explain the gap.

### Age, BMI and children

![Correlation matrix for age, BMI, number of children and medical charges.](images/charges-correlation.webp)

The bottom row shows that charges had a stronger linear association with age (r = 0.30) than with BMI (r = 0.20) or number of children (r = 0.068). Smoking status appears in the pair plot and is excluded from this numeric matrix.

## Data and methods

I used the [US Health Insurance Dataset](https://www.kaggle.com/datasets/teertha/ushealthinsurancedataset) from Kaggle. Its seven fields cover age, sex, BMI, children, smoking status, region and medical charges. The notebook renames the source field `sex` to `gender`. That step changes the label only.

1. Profiled numeric distributions and counted records by category with pandas and NumPy.
2. Used a Seaborn correlation heatmap and pair plot to explore relationships among the variables.
3. Grouped charges by smoking status and region, then compared the means.

Both charts come from my original notebook analysis. Charges are the amounts recorded in this sample. They do not establish premiums, claims paid or individual out-of-pocket costs.

## Reporting recommendations and next steps

- Show the median, mean and group size together in cost reports.
- Compare regions within similar age groups and smoking categories before interpreting geographic differences.
- Calculate group medians and confidence intervals to assess how sensitive the comparisons are to unusually high charges.

## Reproduce the analysis

Download the Kaggle file and save it as `data/insurance.csv` under the project folder. From that folder, run the following commands and execute the notebook cells in order.

```bash
python -m pip install jupyter pandas numpy seaborn matplotlib
jupyter notebook insurance-analysis.ipynb
```

The raw CSV and individual record previews are excluded from this repository.
