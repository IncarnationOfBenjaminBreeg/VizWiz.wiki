# 📈 distributions.R

**Builds distribution diagrams that reflect the quantity of responses within and above specified SLA intervals.**

---

## 🧩 Examples
| Single | Comparison |
|--------|----------|
| ![](https://github.com/IncarnationOfBenjaminBreeg/VizWiz/blob/main/images/distrib_single.png) | ![](https://github.com/IncarnationOfBenjaminBreeg/VizWiz/blob/main/images/distrib_compar.png) |

---

## 🧠 Concept

> *When presenting or analyzing results, summary statistics like the median and percentiles provide only a partial picture. It is also crucial to quantify what proportion of results fall within a specific interval versus those that lie outside it. While a line chart of the distribution can be difficult for an unprepared audience to interpret, a histogram is often more effective for this purpose. A common challenge, however, is determining meaningful intervals and an appropriate range, as the distribution's tail can be very long. One practical approach is to use a critical value—such as an SLA—as a benchmark and divide the range from zero up to that value into ten intervals.*

So, an enhanced distribution chart dividing data into SLA-defined intervals and over-limit values is here.

Also, comparing distributions visually is tricky — overlapping transparent bars reduce clarity heavily.  
To solve this, **textured bars** (where supported) are used to distinguish multiple datasets. This approach, of course won't work with 3 distributions, only with a pair.

In addition:
- The chart shows a **median (or 95th percentile)** line.
- Indicates when the median falls outside chart bounds.

---

## 📊 Input Data

```csv
response,group
1605,Login
1034,GetTime
93,Logout
```

Or use the built-in data generation in the script.

---

## ⚙️ Usage

```r
distrib_single(data_original, your_request_type_to_filter, your_sla)
distrib_compare(data_original, "Original", data_comparison, "Comparison", your_request_type_to_filter, your_sla)
```

---

## 🎨 Chart Settings

Customise via the `####CHART SETTINGS####` section in the script.