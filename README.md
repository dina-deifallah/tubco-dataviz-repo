# Data Analysis and Visualization with Python

Course material for data analysis with **pandas**, data visualization with **Plotly** and interactive dashboards with **Streamlit**. Every lesson is a Jupyter notebook that you can run from top to bottom.

## Repository structure

```
├── pandas/               lessons on data analysis with pandas
├── plotly/               lessons on data visualization with Plotly
├── streamlit/            example Streamlit dashboards
├── assignment_answers/   class exercises and their solutions
├── data/                 datasets used in the lessons and exercises
└── cheatsheets/          reference sheets (pandas, Plotly, Streamlit, Python, Markdown, regex, bash, Jupyter)
```

## Getting started

1. Clone or download this repository.
2. Install Python 3.10 or later and the libraries used in the course:

   ```bash
   pip install jupyterlab pandas numpy plotly seaborn openpyxl streamlit
   ```

3. Start Jupyter from the repository folder and open a notebook:

   ```bash
   jupyter lab
   ```

The notebooks load data with relative paths such as `../data/penguins_clean.csv`, so open them from inside their own folder and keep the folder structure as it is.

New to Jupyter? Start with [pandas/notebook_intro.ipynb](pandas/notebook_intro.ipynb) and the Jupyter shortcuts cheat sheet in [cheatsheets/](cheatsheets/).

## Datasets

All the datasets are in [data/](data/). These are the main ones:

| Dataset | Used in |
|---|---|
| `penguins_clean.csv` | pandas intro, wrangling, aggregation, Plotly lessons |
| `large_countries_2015.csv` | slicing, filtering |
| `messy_data.csv` | data cleaning |
| `flights.csv` | datetime |
| `titanic_dataset.csv` | feature engineering, data cleaning exercise |
| `gapminder_population.xlsx`, `gapminder_lifeexpectancy.xlsx` | pandas intro, wrangling |
| `bike_rentals.csv` | class exercises |
| `world_happiness_2023.csv` | `.loc` exercise |
| `Global_Superstore2.csv`, `segment_funnel_extended.csv` | hierarchical plots |
| `world_development.csv`, `*.geojson` | choropleth maps |

Some lessons also use the sample datasets that ship with Plotly (`px.data.gapminder()`, `px.data.tips()` and others), so they need no file.

Other datasets in the folder, such as `airbnb_london.csv`, `netflix_catalogue.csv`, `co2_emissions.csv` and `global_energy_mix.csv`, are good starting points for your own project.

## Lessons

### Part 1: Data analysis with pandas

| # | Lesson | Topics | Notebook |
|---|---|---|---|
| 1 | Intro to Pandas I | Series and DataFrames, importing and exporting data, summary methods | [pandas_intro.ipynb](pandas/pandas_intro.ipynb) |
| 2 | Intro to Pandas II | Indexing and slicing with `loc` and `iloc`, filtering | [slicing.ipynb](pandas/slicing.ipynb), [filtering.ipynb](pandas/filtering.ipynb) |
| 3 | Data Cleaning | Missing values, wrong formats, wrong data, duplicates, the datetime class | [cleaning.ipynb](pandas/cleaning.ipynb), [datetime.ipynb](pandas/datetime.ipynb) |
| 4 | Data Wrangling | Tidy data, `melt` and `pivot` | [wrangling.ipynb](pandas/wrangling.ipynb) |
| 5 | EDA I | Grouping and aggregation, pivot tables | [aggregation.ipynb](pandas/aggregation.ipynb) |
| 6 | Practice: EDA with Pandas I | Class exercise on data analysis | [class_exercise_part1_data_manipulation.ipynb](assignment_answers/class_exercise_part1_data_manipulation.ipynb) |
| 7 | EDA II | Feature engineering, combining datasets with `concat` and `merge` | [intro_to_FeatEng.ipynb](pandas/intro_to_FeatEng.ipynb), [concat_and_merge_tutorial.ipynb](pandas/concat_and_merge_tutorial.ipynb) |

### Part 2: Data visualization with Plotly

| # | Lesson | Topics | Notebook |
|---|---|---|---|
| 8 | Introduction to Data Viz with Plotly | Figure structure, graph objects, Plotly Express, customizing figures | [plotly_introduction.ipynb](plotly/plotly_introduction.ipynb) |
| 9 | Practice: EDA with Pandas II | Choose a dataset for your project and explore it | Your own notebook |
| 10 | Common plots I | Bar charts (counts, ranking, grouped, stacked, error bars), line charts | [plotly_common_I.ipynb](plotly/plotly_common_I.ipynb) |
| 11 | Common plots II | Pie and donut charts, histograms, boxplots, heatmaps | [plotly_common_II.ipynb](plotly/plotly_common_II.ipynb) |
| 12 | Hierarchical plots | Treemaps, sunburst charts, funnel charts | [plotly_hierarchical.ipynb](plotly/plotly_hierarchical.ipynb) |
| 13 | Maps | Choropleth maps with built-in and custom GeoJSON geometries | [plotly_choropleth.ipynb](plotly/plotly_choropleth.ipynb) |
| 14 | Practice: Data Viz with Plotly | Class exercise on data visualization | [class_exercise_part2_data_visualization.ipynb](assignment_answers/class_exercise_part2_data_visualization.ipynb) |

### Part 3: Dashboards with Streamlit

Example dashboards live in [streamlit/](streamlit/). Run one from the repository folder with:

```bash
streamlit run streamlit/diamonds_dashboard/diamonds.py
```

| Dashboard | Description |
|---|---|
| [diamonds.py](streamlit/diamonds_dashboard/diamonds.py) | Diamonds dataset dashboard |
| [diamonds_cvd.py](streamlit/diamonds_dashboard/diamonds_cvd.py) | The same dashboard with a color-vision-deficiency-friendly palette |
| [class_diamonds_dashboard.py](streamlit/diamonds_dashboard/class_diamonds_dashboard.py) | Version built step by step in class |
| [streamlit_agriculture_dashboard.py](streamlit/aggriculture_dashboard/streamlit_agriculture_dashboard.py) | US agricultural exports dashboard |

The dashboards download their data from the internet, so you need a connection to run them. See [streamlit_guide.pdf](streamlit/streamlit_guide.pdf) for a step-by-step guide.

## Exercises

The class exercises use the Washington D.C. bike rental dataset. The task descriptions are in [class_exercises.pdf](assignment_answers/class_exercises.pdf).

| Exercise | Student notebook | Solution |
|---|---|---|
| Exploring a dataset and slicing with `.loc` | [happiness_explore_exercise.ipynb](assignment_answers/happiness_explore_exercise.ipynb) | [happiness_explore_solution.ipynb](assignment_answers/happiness_explore_solution.ipynb) |
| Part I: Bike sharing EDA with pandas | [class_exercise_part1_data_manipulation.ipynb](assignment_answers/class_exercise_part1_data_manipulation.ipynb) | [class_exercise_part1_data_manipulation_answers.ipynb](assignment_answers/class_exercise_part1_data_manipulation_answers.ipynb) |
| Part II: Bike sharing data viz with Plotly | [class_exercise_part2_data_visualization.ipynb](assignment_answers/class_exercise_part2_data_visualization.ipynb) | [class_exercise_part2_data_visualization_answers.ipynb](assignment_answers/class_exercise_part2_data_visualization_answers.ipynb) |

Try to solve each exercise on your own before you open the solution.

## License

[MIT](LICENSE)
