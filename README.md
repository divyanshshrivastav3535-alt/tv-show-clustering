# Grouping TV shows for a streaming catalogue

Which shows belong on the same shelf? K-Means grouped 2,408 TV shows using catalogue metadata. A second method, Ward hierarchical clustering, kept **65 of 66** shows from the multi-country group together. That makes this group a promising starting point for a *Stories Across Borders* collection.

[View the notebook with saved outputs](tv_shows_project.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/divyanshshrivastav3535-alt/tv-show-clustering/blob/main/tv_shows_project.ipynb) · [View the dataset](data/netflix_titles.csv)

## Five possible shelves

The last column shows the percentage of each K-Means group that landed in its closest matching Ward cluster.

| K-Means group | Shows | Distinguishing features | Largest Ward overlap |
| --- | ---: | --- | ---: |
| Short series across genres | 1,060 | 1.3 seasons and 3.0 genres on average | 98.3% |
| Short series for older viewers | 603 | Highest mean maturity score, 2.6 out of 3 | 86.1% |
| Young audiences | 530 | 66.4% carry the Kids' TV tag | 78.1% |
| Long-running series | 149 | 6.5 seasons on average | 90.6% |
| Shows spanning several countries | 66 | 3.5 countries on average | 98.5% |

The young-audience group has the weakest agreement. Editors should check individual age ratings before featuring titles for children. The catalogue contains no viewing history, so these groups cannot predict demand.

## Method

1. Standardise season count, release year, maturity, genre count and country count so that release year does not dominate distances.
2. Compare K-Means inertia for one through eight groups. There is no sharp elbow, so five is a practical editorial choice. Use ten initialisations and a random seed of 42. Check the Kids' TV tag only after fitting.
3. Draw a Ward dendrogram for 40 sampled shows and compare the two methods across the full catalogue.
4. Repeat K-Means without country count. The 66 multi-country shows then spread across all five groups.

## Run the notebook

In Colab, choose **Runtime → Run all**. The notebook reads the CSV from this repository if no local copy is present.

For local use, clone the repository, install the dependencies with `python -m pip install -r requirements.txt` and open `tv_shows_project.ipynb` in Jupyter. Keep the CSV in `data/`.

## Data

The [TidyTuesday Netflix catalogue snapshot from 20 April 2021](https://github.com/rfordatascience/tidytuesday/tree/main/data/2021/2021-04-20) contains 7,787 titles, including 2,410 TV shows. Two shows lack an age rating and were excluded. The analysis counts a missing country as one country.
