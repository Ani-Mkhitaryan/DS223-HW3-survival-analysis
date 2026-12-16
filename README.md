# DS 223 Homework 3 | Survival analysis

Ani Mkhitaryan · Marketing Analytics

[Open the analysis and two-paragraph report](Survival_Analysis.ipynb)

I compared four accelerated failure time models on 1,000 Telco subscribers, checked one-year churn predictions on a held-out sample and estimated 24-month customer lifetime value. The final section considers how prediction errors affect the annual retention budget.

## Running the notebook

1. Open Survival_Analysis.ipynb in Google Colab or a local Jupyter environment. For a local installation, run `python -m pip install -r requirements.txt`.
2. Place the course CSV in the working directory as `telco.csv`. Colab also prompts for the file if it is missing. The repository excludes the subscriber records and generated customer scores.
3. Run the cells in order. The split uses seed 223. The notebook writes curves.png, final_model.json and customer_clv.csv to the working directory.

## Interpretation

The hypothetical margin is 1,300 AMD per month at a 10% annual discount rate. The campaign scenarios are planning assumptions. The validation exercise found that the model overestimated churn, especially for the highest-risk group. The lower spending scenario reflects that uncertainty.
