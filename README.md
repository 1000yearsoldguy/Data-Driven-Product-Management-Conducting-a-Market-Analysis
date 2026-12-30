# Data-Driven Product Management: Conducting a Market Analysis

![gym](gym.png)

A Python market analysis of Google Trends search data for the fitness industry. Acting as a product manager for a fitness studio, the analysis gauges global and national demand for "workout"-related keywords to identify growth opportunities for digital fitness products.

## Overview

The notebook analyzes monthly worldwide search interest (Google Trends index, 0–100) from **March 2018 to March 2023**, plus country-level interest for 250 countries and territories. It answers four business questions:

1. **Peak global interest:** When did worldwide search interest in "workout" peak? → **2020** (`year_str = "2020"`)
2. **Keyword shifts:** What was the most popular keyword during COVID-19, and what is it now?
   - During COVID (Mar 2020 – Jun 2021): **home workout** (`peak_covid = "home workout"`)
   - Current (latest month, Mar 2023): **gym workout** (`current = "gym workout"`)
3. **Country comparison:** Which of the United States, Australia, or Japan has the highest interest in "workout"? → **United States** (index 100 vs. Australia 77, Japan 1) (`top_country = "United States"`)
4. **Market expansion:** Which of the Philippines or Malaysia has higher interest in "home workout"? → **Philippines** (index 52 vs. Malaysia 47) (`home_workout_geo = "Philippines"`)

**Takeaway:** Home fitness demand spiked during the pandemic but has since given way to gym-oriented searches, while the Philippines represents the stronger market for a virtual home-workout offering.

## Repository Structure

```
.
├── data/
│   ├── workout.csv              # Monthly worldwide interest for "workout"
│   ├── three_keywords.csv       # Monthly worldwide interest for "home workout", "gym workout", "home gym"
│   ├── workout_geo.csv          # Country-level interest for "workout" (2018–2023)
│   └── three_keywords_geo.csv   # Country-level interest for the three keywords (2018–2023)
├── notebook.ipynb               # Analysis, visualizations, and answers
├── gym.png                      # Header image
└── README.md
```

## Data

All datasets are CSV files in `data/`. Search interest values follow the Google Trends index (0–100, relative popularity), not absolute search volume.

### `workout.csv` (61 rows, Mar 2018 – Mar 2023)

| Column | Description |
|---|---|
| `month` | Month when the data was measured (`YYYY-MM`). |
| `workout_worldwide` | Popularity index (0–100) of the keyword "workout" worldwide. |

### `three_keywords.csv` (61 rows, Mar 2018 – Mar 2023)

| Column | Description |
|---|---|
| `month` | Month when the data was measured (`YYYY-MM`). |
| `home_workout_worldwide` | Popularity index (0–100) of "home workout" worldwide. |
| `gym_workout_worldwide` | Popularity index (0–100) of "gym workout" worldwide. |
| `home_gym_worldwide` | Popularity index (0–100) of "home gym" worldwide. |

### `workout_geo.csv` (250 rows)

| Column | Description |
|---|---|
| `country` | Country or territory where the data was measured. |
| `workout_2018_2023` | Popularity index (0–100) of "workout" over the 2018–2023 period. |

### `three_keywords_geo.csv` (250 rows)

| Column | Description |
|---|---|
| `Country` | Country or territory where the data was measured. |
| `home_workout_2018_2023` | Popularity index (0–100) of "home workout" over 2018–2023. |
| `gym_workout_2018_2023` | Popularity index (0–100) of "gym workout" over 2018–2023. |
| `home_gym_2018_2023` | Popularity index (0–100) of "home gym" over 2018–2023. |

> **Note:** The geo files contain missing values (blank cells) for countries with insufficient search data; the analysis filters to the countries of interest, which all have valid values.

## Methodology

- **Libraries:** `pandas` (data loading, reshaping, aggregation) and `matplotlib` (line charts).
- **Peak detection:** `idxmax()` on the monthly `workout_worldwide` series, then extracting the year from the corresponding month.
- **COVID period:** Defined as **2020-03 to 2021-06**; keyword interest summed across months in that window to find the leading keyword.
- **Current period:** The latest month in the dataset (2023-03); highest-interest keyword selected.
- **Geographic comparisons:** Filtered to the specified countries and ranked by the relevant 2018–2023 interest index.

## Getting Started

### Prerequisites

- Python 3.9+
- `pandas`
- `matplotlib`
- Jupyter (Notebook or JupyterLab)

Install dependencies:

```bash
pip install pandas matplotlib jupyter
```

### Run the Analysis

```bash
git clone https://github.com/1000yearsoldguy/Data-Driven-Product-Management-Conducting-a-Market-Analysis.git
cd Data-Driven-Product-Management-Conducting-a-Market-Analysis
jupyter notebook notebook.ipynb
```

Run all cells from the repository root so the relative `data/...` paths resolve. For non-interactive execution:

```bash
jupyter nbconvert --to notebook --execute notebook.ipynb
```

## Results Summary

| Question | Variable | Result |
|---|---|---|
| Peak year for global "workout" search | `year_str` | `"2020"` |
| Most popular keyword during COVID (Mar 2020 – Jun 2021) | `peak_covid` | `"home workout"` |
| Most popular keyword currently (Mar 2023) | `current` | `"gym workout"` |
| Highest interest among US, Australia, Japan | `top_country` | `"United States"` |
| Higher home-workout interest: Philippines vs. Malaysia | `home_workout_geo` | `"Philippines"` |

## Author

[1000yearsoldguy](https://github.com/1000yearsoldguy)
