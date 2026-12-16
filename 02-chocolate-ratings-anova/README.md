# Chocolate Ratings: ANOVA and Statistical Comparisons

Demonstrate hypothesis testing, assumption checks, effect sizes and multiple comparisons of chocolate ratings across hypothetical cocoa-origin groups.

## Project provenance

This is a **refactored portfolio demonstration** based on an earlier Google Colab coursework notebook authored by Patricio Mijares González (`2_ANOVA_Patricio_f.ipynb`). The demonstration has been rewritten for clarity, methodological consistency and reproducibility. It is **not** a validated reproduction of the original academic results.

## Dataset and privacy

This version uses **synthetic / simulated data** generated directly inside the notebook. No confidential client, employer, or academic team records are included. All quantitative findings describe synthetic data only and must not be interpreted as real-world business performance.

## Reproduce

1. Use Python 3.11+ and create a virtual environment.
2. Install dependencies: `pip install -r requirements.txt`.
3. Open `analysis.ipynb` in Jupyter or Google Colab and run all cells in order.
4. Set `SEED` in the notebook if you want to generate a different synthetic sample.

## Methods and technical notes

- Compares classical one-way ANOVA and Welch ANOVA.
- Includes visual inspection, Shapiro tests, Brown–Forsythe variance test and eta squared.
- Tukey HSD is educational and should not replace a variance-robust post hoc test where appropriate.

## Further development

- Compare model assumptions on an openly licensed real dataset.
- Add automated tests and a CI workflow after reviewing the notebook.

## Disclaimer

Educational demonstration only. Results are not investment advice, forecasts, or evidence about a real organization.
