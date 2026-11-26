# Predicting and Explaining Where Rural Ugandan Women Drop Out of the Maternal Continuum of Care

A woman and her newborn are best protected when she completes the whole **maternal continuum of care (CoC)**: at least **four antenatal care (ANC) visits**, **delivery in a health facility**, and a **postnatal check (PNC)** by a skilled provider **within 2 days** of birth. Using the 2016 Uganda Demographic and Health Survey (UDHS), this project:

1. measures where rural Ugandan mothers leave the continuum (the care *cascade*);
2. trains and compares classifiers (logistic regression, random forest, XGBoost) that predict which women drop out;
3. analyses which features actually help, including features that *look* predictive but add nothing once correlated features are known; and
4. uses explainable ML (odds ratios, permutation importance, SHAP) to show which factors drive dropout **at each stage** (ANC, delivery, PNC).

## Key results

Analytic sample: **8,150 rural mothers** (most recent birth in the 5 years before the UDHS 2016). Train/test = 6,520 / 1,630, stratified.

| | ANC4+ | Facility delivery | PNC ≤ 2 days (skilled) | **Complete CoC** |
|---|---|---|---|---|
| Rural mothers (survey-weighted) | 58.2% | 70.9% | 48.2% | **29.9%** |

* **Where mothers are lost.** In absolute terms, 42% are lost at ANC, 13 points at delivery and 15 points at PNC. Measured against the women still in care at each step, the last step leaks most: **34% of women with ANC4+ and a facility birth get no skilled postnatal check**, and this ranges from 4% (Karamoja) to 48% (Tooro) across regions.
* **Model comparison (test ROC-AUC).** Logistic regression **0.644** [95% CI 0.615–0.673], XGBoost 0.642, random forest 0.634, dummy 0.500. The tree models are not significantly better (paired bootstrap), so **logistic regression is the final model**.
* **Features that matter.** Region (by far), then birth order, the distance barrier, education, wealth and radio. **Features that only seem to matter:** partner's education, phone ownership, household size and the money barrier are associated with dropout on their own but add nothing once correlated features are included. **8 features** give the same AUC as all 23.
* **Stage-specific drivers (conditional models + SHAP).** ANC: poverty and information (radio, wealth, money). Delivery: birth order, education, distance. PNC: almost entirely *region*, i.e. facility practice, not the woman's characteristics.

## Data

* **Source:** Uganda Demographic and Health Survey 2016, Women's Individual Recode (`UGIR7BFL.DTA`), produced by UBOS and ICF and distributed by [The DHS Program](https://dhsprogram.com).
* **Access:** the data are free for research but **licensed to registered users and may not be redistributed**, so they are *not* in this repository (see `.gitignore`). To reproduce the results:
  1. register at dhsprogram.com and request access to the Uganda 2016 DHS;
  2. download the Individual Recode in Stata format (`UGIR7BDT.zip`);
  3. extract it so the file is at `UG_2016_DHS_09242026_424_259973/UGIR7BDT/UGIR7BFL.DTA`, or change `DATA_PATH` in the first code cell of the notebook.
* **Analytic sample:** rural women aged 15–49 with a live birth in the 5 years before the survey (most recent birth), excluding the few whose outcome cannot be determined because of "don't know" answers.

## How to run

```bash
pip install -r requirements.txt
```

```bash
jupyter nbconvert --to notebook --execute --inplace maternal_coc_dropout.ipynb
```

Or open the notebook in Jupyter or VS Code and run all cells. A full run takes a few minutes on an ordinary laptop. All random seeds are fixed (`SEED = 42`).


## Authors

* Mwesigye Jordan Alvin (ORCID [0009-0002-5846-2243](https://orcid.org/0009-0002-5846-2243))
* Kisiibo Allan (ORCID [0009-0002-7672-0103](https://orcid.org/0009-0002-7672-0103))
