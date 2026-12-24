# Email Campaign A/B Test Analysis

Did a new email subject line (Treatment) beat the existing one (Control)? A test on 5,000 users (about 2,500 per group), analysed with Python and two-proportion Z-tests.

## Results

| Metric | Control | Treatment | p-value | Significant at 0.05 |
|---|---|---|---|---|
| Open rate | 21.64% | 25.40% | 0.0017 | Yes |
| Click rate | 5.64% | 6.64% | 0.141 | No |
| Conversion rate | 0.88% | 0.84% | 0.878 | No |
| Avg. revenue per user | $0.70 | $0.55 | not tested | - |

![Control vs Treatment](images/AB_Test_Control_vs_Treatment_Chart.png)

## Conclusion

The new subject line raised open rate. There is no clear evidence that it changed clicks or conversions, so the email body, offer and landing page are worth investigating next.

## Data cleaning

- Removed 15 duplicate rows.
- Filled 10 missing device values as `unknown`.

## Project structure

```
data/        raw CSV
notebooks/   analysis notebook
images/      chart
reports/     written report
```

## How to run

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook Email_Campaign_A_B_Test_Analysis.ipynb
```

## Tools

pandas, statsmodels, matplotlib
