# Shopping Trends EDA & Customer Segmentation

Exploratory analysis of a 3,900-row customer shopping dataset, covering the standard EDA
workflow (distributions, groupbys, pivot tables) plus a few extras: correlation analysis,
outlier detection, significance testing, feature engineering, and a KMeans-based customer
segmentation.

The goal wasn't just to make charts, but to check whether the patterns those charts suggest
actually hold up - several of them don't.

## Dataset

[Customer Shopping Trends Dataset](https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset/data)
from Kaggle (synthetic data) - 3,900 rows, 19 columns covering customer demographics,
purchase details, and shopping behavior.

## What's in here

- **Data quality checks** - nulls, duplicates, range validation on purchase amount and
  review rating
- **Distributions** - age, gender, subscription status, color, purchase amount
- **Groupby / pivot analysis** - spend by category, season, payment method, size, location
- **Correlation heatmap** on the numeric columns
- **Outlier detection** on purchase amount using the IQR method
- **Statistical testing** - an independent t-test (gender vs. review rating) and a one-way
  ANOVA (category vs. purchase amount), to check whether visual differences in the plots are
  statistically real or just noise
- **Feature engineering** - age buckets, discount effectiveness by category
- **Customer segmentation** - KMeans clustering (with an elbow plot to pick `k`) on age,
  purchase amount, previous purchases, and review rating

## Key findings

- The dataset is clean going in - no nulls, no duplicates, no out-of-range values.
- Category and discount status have **no significant effect** on purchase amount
  (ANOVA p = 0.225). Average spend across categories sits in a tight $57-60 range.
- Gender has **no significant effect** on review rating (t-test p = 0.611), despite what
  the box plot alone might suggest.
- No real outliers in purchase amount - the IQR bounds comfortably cover the full range.
- Segmentation turned up the most useful signal: one cluster of older, high-spending,
  loyal customers stands out as the strongest segment, while a younger, decent-spending
  cluster shows the lowest satisfaction of the group - a mismatch worth digging into
  further (shipping type and item category are reasonable next places to look).
