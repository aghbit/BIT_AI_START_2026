# Images in the notebook

The notebook loads these files by their `raw.githubusercontent.com` URLs, so they show up in Colab, Jupyter, VS Code
and GitHub alike.

## Made for the notebook

Drawn with matplotlib from the notebook's own data (the penguins after `dropna()`, the same splits and models). Species and cluster colours are the
notebook's `SPECIES_COLORS` and `CLUSTER_COLORS`. The text uses the fonts Figtree and IBM Plex Mono
(both SIL Open Font License 1.1).

| file | what | notebook cell |
|---|---|---|
| `00_reguly_czy_przyklady.webp` | traditional programming (data + rules → answers) next to machine learning (data + answers → rules = model) | "Trzy rodzaje pytań" |
| `00_trzy_rodzaje_zadan.webp` | regression, classification and clustering, each on the penguins | "Trzy rodzaje pytań" |
| `01_macierz_wiersze_kolumny.webp` | `measurements[0]` is a row (one penguin), `measurements[:, 1]` a column (one feature) | section 1, indexing |
| `01_wagi_macierz_razy_wektor.gif` | animation: `measurements @ weights`, row by row → 18.1, 18.6, 19.5 | section 1, weights |
| `01_zgadujemy_wagi.webp` | Task 1: the guessed line `w = 50, b = −5900` and its three errors | after Task 1 |
| `02_dataframe_series.webp` | `penguins.head()`: the whole table is a DataFrame, one column a Series, the boxed index column lacks `3` | section 2, intro |
| `03_X_i_y.webp` | a photo of an Adelie with an arrow to its row (one observation), one column marked as a feature, `X` (the four measurements, (333, 4)) and `y` (the species, (333,)). The photo is the Adelie listed under "From the internet", so this file is CC BY-SA 4.0 | section 3, X and y |
| `03_fit_predict.webp` | `fit` on the training set gives `w = 50.5 g/mm`, `b = −5934 g`; `predict` on the test set | section 3, intro |
| `03_zbior_treningowy_testowy.webp` | the 249 / 84 split of `train_test_split(..., random_state=0)` | section 3, split |
| `03_model_bazowy_mae.webp` | `DummyRegressor` (always 4245 g) on the test penguins, MAE ≈ 736 g | section 3, MAE |
| `04_ktora_prosta.gif` | animation: the line turns from flat (157.1 mln) through too steep (79.3 mln) to the best fit (38.9 mln); squares of the errors for 20 training penguins, sum over all 249 | section 4, intro |
| `05_knn_sasiedzi.gif` | animation: the circle around penguin C (44 mm, 18 mm) grows over its 5 nearest neighbours (scaled features, as the notebook's pipeline); 3 Adelie : 2 Chinstrap | section 5, intro |
| `05_knn_skalowanie.webp` | the 5 nearest neighbours of a new penguin (bill depth 14 mm, 4250 g) without scaling (5 Adelie, all within 25 g) and after `StandardScaler` (5 Gentoo) | section 5, scaling |
| `06_drzewo_decyzyjne.webp` | the top two levels of a tree trained on the penguins, with the path of one test penguin | section 6, intro |
| `06_las_losowy.webp` | real trees from the notebook's forest: the first 4 as the chain of questions on the test penguin's path and its vote, trees 5–20 drawn whole, and the 100 votes (69 Adelie, 31 Chinstrap) | section 6, intro |
| `07_kmeans_krok_po_kroku.gif` | animation: k-means step by step (two scaled features, three starting penguins, 5 iterations), with a trail of each centre's path; the frame says that the notebook uses all four features | section 7, intro |
| `08_wyniki_na_pingwinach.webp` | small versions of every method, with the scores of the summary table | section 8, table |

## From the internet

| file | source | author | licence |
|---|---|---|---|
| `01_broadcasting_skalar.webp` | [`broadcasting_1.svg`](https://github.com/numpy/numpy/blob/main/doc/source/user/broadcasting_1.svg), [NumPy: Broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html) | NumPy Developers | BSD-3-Clause |
| `01_broadcasting_macierz_wektor.webp` | [`broadcasting_2.svg`](https://github.com/numpy/numpy/blob/main/doc/source/user/broadcasting_2.svg), same page | NumPy Developers | BSD-3-Clause |
| `01_transpozycja.gif` | [File:Matrix transpose.gif](https://commons.wikimedia.org/wiki/File:Matrix_transpose.gif) | Lucas Vieira | public domain |
| `02_pingwiny_zdjecia.webp` and `03_X_i_y.webp`, Adelie | [Hope Bay-2016-Trinity Peninsula–Adélie penguin (Pygoscelis adeliae) 04.jpg](https://commons.wikimedia.org/wiki/File:Hope_Bay-2016-Trinity_Peninsula%E2%80%93Ad%C3%A9lie_penguin_(Pygoscelis_adeliae)_04.jpg) | Godot13 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `02_pingwiny_zdjecia.webp`, Chinstrap | [South Shetland-2016-Deception Island–Chinstrap penguin (Pygoscelis antarctica) 04.jpg](https://commons.wikimedia.org/wiki/File:South_Shetland-2016-Deception_Island%E2%80%93Chinstrap_penguin_(Pygoscelis_antarctica)_04.jpg) | Godot13 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `02_pingwiny_zdjecia.webp`, Gentoo | [Gentoo Penguin at Cooper Bay, South Georgia.jpg](https://commons.wikimedia.org/wiki/File:Gentoo_Penguin_at_Cooper_Bay,_South_Georgia.jpg) | Liam Quinn | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) |
| `02_wybieranie_kolumn.webp` | [`03_subset_columns.svg`](https://github.com/pandas-dev/pandas/blob/main/doc/source/_static/schemas/03_subset_columns.svg), [pandas: How do I select a subset of a DataFrame?](https://pandas.pydata.org/docs/getting_started/intro_tutorials/03_subset_data.html) | pandas development team | BSD-3-Clause |
| `02_filtrowanie_wierszy.webp` | [`03_subset_rows.svg`](https://github.com/pandas-dev/pandas/blob/main/doc/source/_static/schemas/03_subset_rows.svg), same page | pandas development team | BSD-3-Clause |
| `02_groupby.webp` | [`06_groupby_select_detail.svg`](https://github.com/pandas-dev/pandas/blob/main/doc/source/_static/schemas/06_groupby_select_detail.svg), [pandas: How to calculate summary statistics](https://pandas.pydata.org/docs/getting_started/intro_tutorials/06_calculate_statistics.html) | pandas development team | BSD-3-Clause |
| `05_knn_wybor_k.webp` | [File:KnnClassification.svg](https://commons.wikimedia.org/wiki/File:KnnClassification.svg) | Natana Jadri (AnAj), as stated on Commons | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |

The SVGs were rasterized at twice their display width, white margins trimmed. Nothing else was changed in them.

The three photos were cropped and set side by side with the species names, in the notebook's species colours.
Because the photos are CC BY-SA, `02_pingwiny_zdjecia.webp` and `03_X_i_y.webp` are shared under CC BY-SA 4.0.
The notebook's captions under them name the authors, link the sources and licences, and say that the photos were
cropped.
