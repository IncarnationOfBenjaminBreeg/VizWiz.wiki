# 📊 and_candles_for_all.R

**Builds candles that reflect percentiles, outliers, and pass/fail ratio.**

---

## 🧩 Example

![](https://github.com/IncarnationOfBenjaminBreeg/VizWiz/blob/master/images/candles_chart.png)

---

## 🧠 Concept

> *During a big part of my career I was thinking about how to visualise response times in the timeline to effectively see all the potential problems in a timeframe. Regular chart of lines or dots will squeeze the data in case any outliers appear, so there should be aggregation. But aggregation at the same time masks the outliers, which might be important to understand the big picture. So, is there a way to achieve two goals at the same time somehow?*

This visualisation takes a whiskers boxplot and enhances it so candle-like segments to produce a more accessible and meaningful display of response time changes over time.

We divide the entire input time interval into defined fixed interval by the principle of 'quantity', not fixed rounded interval (e.g. 20 instead of 5 minutes), and visualises data for each 'candle' as:

- Lower percentile (default: `min value` or `0p`)
- Higher percentile (default: `95p`)
- Total ratio of passed and failed requests during the particular time interval of the candle
- Outliers above the higher percentile:
  - The main chart shows values within a pre-set multiplier of `max(95p)` (*for example, everything that fits maximum observed 95th percentile in the whole timeframe, multiplied by 1.5*)
  - All outliers higher than that appear in a secondary squeezed view above, *which generally aims to give you an idea of how many inadequate outliers are located in the particular interval (if there are any)*
  - Outliers share the same colouring logic as success/failure, which gives you an idea, were the outliers failures (by timeout) or still success, but slow.

---

## 📊 Input Data

```csv
timeStamp,elapsed,label,success
2024/02/19 14:07:28.070,1605,Login,TRUE
2024/02/19 14:08:28.070,1034,GetTime,TRUE
2024/02/19 14:09:28.070,93,Logout,FALSE
```

Column names can vary — specify them in your code or use built-in data generation.

---

## ⚙️ Usage

You can generate the necessary data prior to usage:
```r
data <- generate_sample_data(
  n = 10000,
  start_time = "2024-01-01 00:00:00",
  end_time = "2024-01-01 01:00:00",
  labels = c("Type1", "Type2", "Type3"),
  elapsed_interval = c(100, 1000),
  success_prob = 0.8,
  outlier_prob = 0.05,
  outlier_range = c(15000, 30000)
)
```
...or you can read it from CSV file:
```r
read_data_from_csv(filepath)
```

Then:
```r
legend_chart <- create_legend_chart(config)
charts <- generate_charts_for_all_groups(data, config, legend_chart)
print(charts)
```

---

## 🎨 Chart Settings

Use the section `####CHART SETTINGS####` in the script to customise appearance and parameters.

## 😱 Interactive version

There is an interactive version of the candles chart.

![](https://github.com/IncarnationOfBenjaminBreeg/VizWiz/blob/master/images/candles_interactive_chart.png)

You can look at working example in the ![and_candles_for_all_example.html](https://github.com/IncarnationOfBenjaminBreeg/VizWiz/blob/master/images/and_candles_for_all_example.html).