# Predicting Excellent Coffee Before Cupping

**A CRISP-DM study of the CQI Arabica database**
Machine Learning and Data Mining · Digital Transformation Management · University of Bologna
Author: Andrea Lacquaniti

## Question

Coffee quality is established by *cupping*: certified graders taste a sample and score it on a 100-point scale. It is slow and costly. This project asks:

> Using only information available **before** cupping (lot origin, variety, processing and green-bean grading), can we rank coffee lots by their chance of scoring **Excellent (≥ 85 SCA points)**, so that an importer can prioritise which lots to cup?

A secondary task sorts lots into the three SCA quality levels (< 80, 80–84.99, ≥ 85).

## Repository contents

| Path | Content |
|---|---|
| `code/Coffee_CRISP_DM.ipynb` | The full analysis, one Colab notebook, organised by CRISP-DM phase |
| `paper/` | Overleaf source of the four-page IEEE paper (`main.tex`, `refs.bib`, `figures/`) |
| `paper/Coffee_IEEE_paper.pdf` | Compiled paper |
| `results/coffee_results.zip` | Tables (CSV) and figures produced by the notebook |
| `slides/` | Presentation (10 minutes) |

## How to run the code

1. Open [Google Colab](https://colab.research.google.com), choose *File → Upload notebook* and select `code/Coffee_CRISP_DM.ipynb`.
2. Keep the default CPU runtime and choose *Runtime → Run all*. It takes about 4–8 minutes.
3. The notebook downloads the data by itself and saves all tables and figures to `coffee_results/`. The last cell packs them into `coffee_results.zip`, which you can download from the *Files* pane.

No other file or installation is needed: all libraries (pandas, scikit-learn, matplotlib, scipy) are preinstalled in Colab. Random seeds are fixed, so every run gives the same numbers.

## Data

- **Source:** CQI Arabica reviews scraped from the Coffee Quality Institute by J. LeDoux, [`arabica_data_cleaned.csv`](https://github.com/jldbc/coffee-quality-database/blob/master/data/arabica_data_cleaned.csv) in the [coffee-quality-database](https://github.com/jldbc/coffee-quality-database) repository.
- **Size:** 1,311 lots graded 2010–2018, 36 countries, 43 columns. One lot with a score of 0 is removed, leaving 1,310.
- **Integrity:** the notebook checks the file's SHA-256 fingerprint (`f99e588f…f6d670`) and stops if the file has changed.
- **Target:** 106 Excellent lots (8.1%), so the classes are strongly imbalanced.

## Method (CRISP-DM)

| Phase | What the notebook does |
|---|---|
| 1. Business understanding | Objective, constraint (pre-cupping information only), goals and success criteria |
| 2. Data understanding | Column roles, score distribution, leakage proof, missing-value analysis (MCAR / MAR / MNAR), errors, redundancies, dependence between lots of the same exporter |
| 3. Data preparation | Cleaning (impossible altitudes, zero moisture), new features (harvest lag, total defects, grading year), "Missing" category, rare categories merged, kNN imputation inside the pipeline |
| 4. Feature selection | Filter (mutual information), wrapper (add or remove one feature), embedded check (permutation importance) |
| 5. Modelling | Baseline, decision tree, kNN, logistic regression, random forest, gradient boosting; imputation methods compared with the model in the loop |
| 6. Evaluation | 5-fold cross-validation grouped by exporter, repeated 5 times; random vs grouped folds; learning curve; precision among top-ranked lots; robustness (≥ 84 threshold, no grading year, train ≤ 2014 / test ≥ 2015); three-level task; bias by country and grading lab; readable decision tree |
| 7. Deployment | Use as a ranking tool for cupping, monitoring, limits |

### Key data decisions

- **Leakage:** the total score equals the sum of the 10 sensory scores in 95% of lots, so the sensory scores are never used as features.
- **Missing values are not random:** they concentrate in some countries and grading labs, and lots with missing values are more often Excellent. No rows are deleted; missing categories become a "Missing" level, and numeric values are imputed inside each training fold.
- **Dependent rows:** some exporters sent up to 155 lots, so every validation split keeps all lots of one exporter on the same side.
- **Grading lab excluded:** it describes the grader, not the coffee, so it is analysed separately in the bias check.

## Main results

| Result | Value |
|---|---|
| Best model | Random forest |
| ROC-AUC (exporter-grouped, 25 folds) | 0.79 (5th–95th percentile 0.63–0.89) |
| Average precision | 0.36, against a 0.09 baseline |
| Train ≤ 2014, test 2015–2018 | AUC 0.81 |
| Cupping the model's top 20% | finds 65 of the 106 Excellent lots (random choice: about 21) |
| Three SCA levels | balanced accuracy 0.56 (chance 0.33) |

The learning curve flattens, so more lots of the same kind would help little: the limit is the information in pre-cupping data and the small number of Excellent lots.

## Limits

- CQI samples are chosen by producers and labs, not drawn at random.
- Scores near 85 differ by less than ordinary disagreement between graders.
- The model favours origins with a strong record (e.g. Ethiopia), which should be monitored as a bias.
- The model supports cupping; it does not replace it.

## Compiling the paper

In Overleaf, choose *New Project → Upload Project* and select a ZIP of the `paper/` folder. The entry point is `main.tex`; compile with pdfLaTeX and BibTeX (IEEE conference template).

## References

- J. LeDoux, *Coffee Quality Database*, GitHub repository, 2018.
- Specialty Coffee Association of America, *SCAA Protocols: Cupping Specialty Coffee*, 2015.
- P. Chapman et al., *CRISP-DM 1.0: Step-by-step data mining guide*, SPSS, 2000.
- R. J. A. Little and D. B. Rubin, *Statistical Analysis with Missing Data*, 2nd ed., Wiley, 2002.
- L. Breiman, "Random forests," *Machine Learning*, 45(1), 2001.
- F. Pedregosa et al., "Scikit-learn: Machine learning in Python," *JMLR*, 12, 2011.
- T. Saito and M. Rehmsmeier, "The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets," *PLoS ONE*, 10(3), 2015.
