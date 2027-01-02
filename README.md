# Marketing A/B Test: Did the Ads Work?

Analysis of a Kaggle marketing experiment with 588,101 users: 564,577 saw ads (test) and 23,524 saw a public service announcement (control).

## Results

| Metric | Value |
|---|---|
| Conversion rate, ads | 2.55% |
| Conversion rate, PSA | 1.79% |
| Difference | 0.77 points (95% CI 0.60 to 0.94) |
| Relative lift | 43% |
| Two-proportion z-test | z = 7.37, p < 0.001 |
| Share of ad-group conversions due to ads | about 30% |
| Extra revenue at an assumed $50 per order | about $217,000 (95% CI $168,000 to $266,000) |

**Recommendation:** continue the campaign, and compare the extra revenue with ad cost before scaling it.

## Limits

- No ad cost data, so profit and return on ad spend are unknown.
- The $50 order value is an assumption.
- Converters saw more ads, but this does not show that more ads cause conversion.
- The dataset does not document how users were assigned to groups.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook A-B_Marketing_Testing.ipynb
```

Data: [Marketing A/B Testing on Kaggle](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing)
