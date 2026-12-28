# Sample Size

# 12. Sample size determination

If your primary outcome is the proportion of articles containing at least one confirmed problem, use the single-proportion sample size formula.

[\
n=\frac{Z_{1-\alpha/2}^{2}p(1-p)}{d^2}\
]

Assuming:

* Confidence level = 95%
* Expected prevalence = 50%
* Absolute precision = 5%

[\
n=\frac{1.96^2\times0.5\times0.5}{0.05^2}\
]

[\
n=384.16\
]

Therefore, at least **385 articles** are required under simple random sampling from a large population, assuming reliable outcome classification.

| Desired precision | Required articles |
| ----------------- | ----------------- |
| ±10%              | 97                |
| ±7%               | 196               |
| ±5%               | 385               |
| ±4%               | 601               |
| ±3%               | 1,068             |
| ±2%               | 2,401             |
| ±1%               | 9,604             |

If computational resources permit, I recommend conducting a census of all eligible articles.

The validation sample requires a separate calculation based on expected sensitivity, specificity, error prevalence, and desired precision. A large automated corpus cannot compensate for inadequate validation.
