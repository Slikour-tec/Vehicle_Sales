# Final BI Report — Vehicle Sales & Market Trends

**Prepared for:** PromptBI Learning Pilot

**Dataset snapshot file:** Vehicle_Sales_Dataset - Vehicle_Sales_Dataset.csv

**Rows loaded:** 363826  
**Rows after basic cleaning:** 363824

## Executive Summary

- Average selling price vs MMR for top models included.

- Correlation between odometer and selling price: **-0.5984**.

- Linear regression (selling_price ~ odometer/1000 + year + condition_code) R² = **0.414**, RMSE = **7241.73**.

- Found **30** strong outliers where price differed from MMR by >25%.

## Top 10 Make-Model by Transactions

| make_model          |   count |
|:--------------------|--------:|
| Nissan Altima       |   12806 |
| Ford F-150          |    9315 |
| Ford Fusion         |    8283 |
| Toyota Camry        |    7751 |
| Ford Escape         |    7727 |
| Ford Focus          |    7063 |
| Honda Accord        |    6344 |
| nan nan             |    6223 |
| Dodge Grand Caravan |    5574 |
| BMW 3 Series        |    5398 |


## Avg Selling Price vs Avg MMR for Top Models

| make_model          |   transactions |   avg_selling_price |   avg_MMR |   avg_price_diff |   avg_price_diff_pct |
|:--------------------|---------------:|--------------------:|----------:|-----------------:|---------------------:|
| BMW 3 Series        |           5398 |            16489    |  16568.7  |           -79.68 |                -0.48 |
| Dodge Grand Caravan |           5574 |            11353.1  |  11472.7  |          -119.6  |                -1.04 |
| Ford Escape         |           7727 |            13931.7  |  14085.8  |          -154.13 |                -1.09 |
| Ford F-150          |           9315 |            18293.2  |  18541.8  |          -248.65 |                -1.34 |
| Ford Focus          |           7063 |             9433.42 |   9652.08 |          -218.67 |                -2.27 |
| Ford Fusion         |           8283 |            12457    |  12679.8  |          -222.75 |                -1.76 |
| Honda Accord        |           6344 |             9657.37 |   9681.4  |           -24.03 |                -0.25 |
| Nissan Altima       |          12806 |            11378.3  |  11464.2  |           -85.92 |                -0.75 |
| Toyota Camry        |           7751 |            11022.1  |  11167    |          -144.9  |                -1.3  |
| nan nan             |           6223 |             8420.48 |   8534.75 |          -114.27 |                -1.34 |


## Regression Results

- odometer: -55.8362
- year_filled: 843.7568
- condition_code: 0.0000

- Intercept: -1678675.43

- R²: 0.4137

- RMSE: 7241.73



## Top Overpriced Transactions (sample)

| make          | model          |   year | trim      |   odometer |   condition |   sellingprice |   mmr |   price_diff_pct |
|:--------------|:---------------|-------:|:----------|-----------:|------------:|---------------:|------:|-----------------:|
| Chevrolet     | Silverado 3500 |   2005 | LS        |     378315 |          21 |           6100 |    75 |          8033.33 |
| Lincoln       | Town Car       |   2003 | Executive |     266564 |          36 |           1800 |    25 |          7100    |
| nan           | nan            |   2005 | nan       |     279103 |          32 |           1500 |    25 |          5900    |
| Chevrolet     | Astro Cargo    |   2003 | Base      |     254730 |         nan |           1400 |    25 |          5500    |
| Ford          | F-150 Heritage |   2004 | XL        |     265521 |           3 |           1300 |    25 |          5100    |
| Hyundai       | Sonata         |   2005 | GL        |     201112 |          25 |           2000 |    50 |          3900    |
| nan           | nan            |   2009 | nan       |     301622 |          27 |           6400 |   175 |          3557.14 |
| BMW           | 3 Series       |   1999 | 323i      |     186907 |          27 |           1800 |    50 |          3500    |
| Chevrolet     | Tahoe          |   2000 | LS        |     347449 |         nan |            900 |    25 |          3500    |
| Chevrolet     | Impala         |   2003 | Base      |     268796 |         nan |            800 |    25 |          3100    |
| Kia           | Optima         |   2001 | SE        |     255003 |          22 |            700 |    25 |          2700    |
| Ford          | F-150          |   2002 | XLT       |     271494 |          19 |           3300 |   125 |          2540    |
| Ford          | F-150          |   2009 | XL        |     269573 |          19 |           3900 |   150 |          2500    |
| Mercedes-Benz | C-Class        |   1998 | C230      |     230488 |          29 |           1300 |    50 |          2500    |
| Chrysler      | LHS            |   2000 | Base      |     223937 |          19 |            650 |    25 |          2500    |


## Top Underpriced Transactions (sample)

| make          | model            |   year | trim          |   odometer |   condition |   sellingprice |   mmr |   price_diff_pct |
|:--------------|:-----------------|-------:|:--------------|-----------:|------------:|---------------:|------:|-----------------:|
| Ford          | E-Series Van     |   2014 | E-250         |      31886 |          41 |              1 | 20800 |          -100    |
| Ford          | F-350 Super Duty |   2002 | XLT           |        nan |           2 |              1 |  7850 |           -99.99 |
| Mercedes-Benz | E-Class          |   2003 | E500          |          1 |          21 |              1 |  7325 |           -99.99 |
| Isuzu         | Rodeo            |   1995 | LS            |     254132 |           1 |              1 |   375 |           -99.73 |
| Chevrolet     | Tahoe            |   2007 | LT            |          1 |          19 |            300 | 17250 |           -98.26 |
| Dodge         | Ram Pickup 1500  |   2004 | SRT-10        |          1 |           1 |            400 | 20700 |           -98.07 |
| Ford          | F-150            |   2011 | XLT           |          1 |           1 |            600 | 26600 |           -97.74 |
| Dodge         | Avenger          |   2013 | SE            |          1 |           1 |            300 | 12400 |           -97.58 |
| Chevrolet     | Silverado 1500   |   2003 | Base          |          1 |           2 |            250 | 10100 |           -97.52 |
| Ford          | Mustang          |   2005 | Deluxe        |          1 |          27 |            200 |  7975 |           -97.49 |
| Dodge         | Ram Pickup 3500  |   2003 | ST            |          1 |         nan |            700 | 27200 |           -97.43 |
| nan           | nan              |   2009 | nan           |          1 |           2 |            100 |  3825 |           -97.39 |
| Ford          | Ranger           |   2008 | XLT           |          1 |          19 |            400 | 14400 |           -97.22 |
| Ford          | Transit Connect  |   2013 | Cargo Van XLT |          1 |           1 |            500 | 17250 |           -97.1  |
| Chrysler      | PT Cruiser       |   2008 | Touring       |      90335 |          25 |            100 |  3425 |           -97.08 |


## Monthly Trend

| month               |   avg_selling_price |   avg_MMR |
|:--------------------|--------------------:|----------:|
| 2014-01-01 00:00:00 |            15556    |   15589.8 |
| 2014-02-01 00:00:00 |            10500    |   11150   |
| 2014-12-01 00:00:00 |            11293.6  |   11580.2 |
| 2015-01-01 00:00:00 |            13288.5  |   13470.2 |
| 2015-02-01 00:00:00 |            13588.5  |   13670.1 |
| 2015-03-01 00:00:00 |            14789    |   15159.9 |
| 2015-04-01 00:00:00 |             9741.89 |   12592.6 |
| 2015-05-01 00:00:00 |            18550.7  |   19803.8 |
| 2015-06-01 00:00:00 |            17520.7  |   18489.9 |
| 2015-07-01 00:00:00 |            16805.5  |   16393.8 |


## Recommendations

- Implement dynamic pricing rules tied to MMR and mileage.
- Audit outliers where price differs > 25%.
- Standardize condition labels and ensure consistent currency formatting.
- Consider building a machine learning model for price prediction.
