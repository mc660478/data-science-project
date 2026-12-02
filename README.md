# Penguin Measurements: Comparing Three Antarctic Species

A small exploratory data analysis project for my data science portfolio.

## Research question

How do body mass, flipper length and bill length differ among the three
penguin species (Adelie, Chinstrap, Gentoo) in this dataset?

## Dataset source and permissions

`penguins.csv` comes from the public **palmerpenguins** dataset, collected by
Dr. Kristen Gorman at the Palmer Station Long-Term Ecological Research site in
Antarctica. It is openly available in the official repository
(https://github.com/allisonhorst/palmerpenguins) under a **CC0 licence**
(no permission needed, attribution appreciated). The copy here was downloaded
from the repository's `inst/extdata/penguins.csv` file on 2026-12-02.

## Methods and tools

- Python (pandas) to load the data and drop rows with missing measurements
- Matplotlib for the two charts (a boxplot and a scatter plot)
- Jupyter Notebook for the whole analysis (`analysis.ipynb`)

## Key findings

After cleaning, 342 of the 344 records are complete (Adelie 151, Gentoo 123,
Chinstrap 68):

| species   | mean body mass (g) | mean flipper length (mm) | mean bill length (mm) |
|-----------|-------------------:|-------------------------:|----------------------:|
| Adelie    | 3700.7             | 190.0                    | 38.8                  |
| Chinstrap | 3733.1             | 195.8                    | 48.8                  |
| Gentoo    | 5076.0             | 217.2                    | 47.5                  |

- Gentoo penguins are clearly the heaviest and have the longest flippers
  (about 37% heavier and 27 mm longer flippers than Adelie).
- Adelie and Chinstrap have very similar body mass, but Chinstrap bills are
  about 10 mm longer on average. In the scatter plot Gentoo separates cleanly,
  while Adelie and Chinstrap overlap on flipper length and differ on bill length.

## One limitation

These penguins were sampled around Palmer Station (islands: Torgersen, Dream,
Biscoe) between 2007 and 2009. The patterns describe this sample and period
only and may not apply to other colonies or years.

## How to run the analysis

1. Install Python 3 and the dependencies:

   ```
   pip install -r requirements.txt
   ```

2. Get the data: download `penguins.csv` from the
   [palmerpenguins repository](https://github.com/allisonhorst/palmerpenguins/blob/main/inst/extdata/penguins.csv)
   and put it in the same folder as the notebook (a copy is included here).

3. Open `analysis.ipynb` in Jupyter Notebook (or JupyterLab) and run all cells
   in order. The two charts in `figures/` are produced by cells in section 4.

### Files

```
analysis.ipynb        the analysis notebook (already run, outputs included)
penguins.csv          the raw public dataset
requirements.txt      Python dependencies
figures/              the two charts saved as PNG
semester-project-macao/   my earlier separate analysis (Macao housing price index)
```
