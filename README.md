# Starbucks Rewards Offer Analysis

Which Starbucks promotional offers actually change customer behavior, and for which customers? An end-to-end SQL + Python analysis of ~17,000 customers and ~300,000 app events, built to answer a practical targeting question rather than just report a completion rate.

**[Read the 1-page project summary (PDF)](./starbucks_rewards_offer_analysis.pdf)** · **[View the full analysis notebook](./starbuck_reward_project_final.ipynb)**

## Problem

Starbucks sends promotional offers (BOGO deals, discounts, informational alerts) through its mobile app, but has no data-driven way to determine which offers actually change purchase behavior versus which are simply claimed by customers who would have bought anyway. Offers were not randomly assigned to customers, so raw completion rates alone can't separate the two, this is an observational dataset, not an A/B test.

## Approach

- Built a customer-level offer funnel (received → viewed → completed) from raw JSON event logs, loaded into a normalized SQLite database and joined with SQL window functions to match offers to specific instances rather than just customer-offer pairs.
- Diagnosed a data-leakage risk in the raw completion metric: ~30% of "completed" offers were triggered before the customer ever viewed them. Engineered a stricter `influenced_completion` flag to isolate purchases plausibly caused by the offer.
- Diagnosed confounding by comparing completers to non-completers on income, age, and tenure *before* any offer was sent, then validated the strongest relationships (income, tenure) with chi-square tests and Cramér's V effect sizes.
- Trained a multivariate logistic regression predicting completion from income, age, tenure, and offer type simultaneously, correcting an initial misspecification (treating tenure as linear) that measurably improved model fit once tenure was re-specified as a category.

## Key Findings

- **Income is the strongest, most independent predictor of completion.** Completion rate rises steadily across income quartiles (36.4% → 71.6% for BOGO, 48.2% → 77.0% for discount), confirmed via chi-square testing (p < 0.001, Cramér's V = 0.19) and logistic regression (~9.7% higher odds of completion per $10,000 of income, independent of tenure).
- **Membership tenure is an underused targeting lever.** Established members (1–3 years) convert at 54.3% (BOGO) / 55.8% (discount), nearly double new members at 27.5% / 31.6%, even though new members currently receive the majority of offer volume (~51%).
- **Income and tenure interact.** The income effect is far larger for Loyal (3yr+) members (14.5% → 60.2% completion across income quartiles, ~4x) than for New members (19.0% → 37.2%, ~2x).
- **Discount offers convert better than BOGO at every income level**, despite requiring a higher spend to complete and being viewed less often.
- **These are associations, not proven causal effects.** Offers weren't randomly assigned, so completers already differing demographically from non-completers before ever receiving an offer is expected in this kind of data, and is addressed throughout via explicit confounder checks rather than treated as a modeling flaw.

## Tools & Techniques

Python (pandas) · SQL (SQLite, window functions, CTEs) · Statistical hypothesis testing (chi-square, t-tests, effect sizes) · Logistic regression · Tableau

## Repo Contents

| File | Description |
|---|---|
| `starbuck_reward_project_final.ipynb` | Full analysis notebook: data cleaning, SQL funnel build, EDA, confounder checks, statistical testing, logistic regression |
| `starbucks_rewards_offer_analysis.pdf` | 1-page portfolio summary with exhibits |

## Data Source

[Starbucks Capstone Challenge dataset](https://www.kaggle.com/datasets) (Starbucks + Udacity), simulated mobile app data: customer profiles, offer portfolio, and event transcripts.
