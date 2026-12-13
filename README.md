# 🩺 Medical Data Visualizer

![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458) ![seaborn](https://img.shields.io/badge/seaborn-visualization-4c72b0) ![License](https://img.shields.io/badge/License-MIT-green)

Explores a dataset of **70,000 patient medical examinations** to see how lifestyle and health measurements relate to **cardiovascular disease**.

Built as part of the [freeCodeCamp Data Analysis with Python](https://www.freecodecamp.org/learn/data-analysis-with-python/) certification.

## What it does

**Data preparation**
- Calculates each patient's **BMI** (`weight ÷ height²`) and adds an `overweight` column (`1` if BMI > 25).
- **Normalizes** cholesterol and glucose so `0` is always good and `1` is always bad.

**Visualizations**
- `draw_cat_plot()`: bar charts comparing cholesterol, glucose, smoking, alcohol, physical activity and overweight, split by patients with and without cardiovascular disease.
- `draw_heat_map()`: a correlation heatmap of all features, after removing incorrect records (diastolic pressure higher than systolic) and height/weight outliers.

## Preview

### Categorical plot
![Categorical plot](catplot.png)

### Correlation heatmap
![Heatmap](heatmap.png)

## Dataset

`medical_examination.csv` has 70,000 rows and 13 columns:

| Column | Meaning |
|---|---|
| `age`, `sex`, `height`, `weight` | Basic patient details |
| `ap_hi`, `ap_lo` | Systolic and diastolic blood pressure |
| `cholesterol`, `gluc` | Cholesterol and glucose level (1 = normal, 2 and 3 = above normal) |
| `smoke`, `alco`, `active` | Smoking, alcohol intake, physical activity (0 or 1) |
| `cardio` | Has cardiovascular disease (0 or 1) |

## Tech stack

- **Python**
- **pandas**: cleaning, BMI calculation, reshaping with `melt`
- **seaborn**: `catplot` and `heatmap`
- **NumPy** and **Matplotlib**

## Project structure

```
medical-data-visualizer/
├── medical_data_visualizer.py   # data prep + both plot functions
├── main.py                      # draws the plots, then runs the tests
├── test_module.py               # unit tests
├── medical_examination.csv      # dataset
├── catplot.png  heatmap.png     # generated charts
└── requirements.txt
```

## Getting started

```bash
git clone https://github.com/sanjaym2607-source/medical-data-visualizer.git
cd medical-data-visualizer

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
python main.py                  # draws the charts and runs the tests
```

## Running the tests

```bash
python -m unittest test_module
```

## Acknowledgements

Project brief, dataset and tests by [freeCodeCamp](https://www.freecodecamp.org/).

## License

The code I wrote for this project (my solution) is released under the [MIT License](LICENSE).

The project template, `main.py`, `test_module.py`, and the dataset come from freeCodeCamp or the original data sources. They are not covered by my license and remain the property of their respective owners.
