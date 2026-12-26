# The Sample Complexity of Auditing Multicalibration

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/the-sample-complexity-of-auditing-multicalibration.html) | [DOI](https://doi.org/10.5281/zenodo.25645784)

How many labeled samples does it take to audit a given predictor for multicalibration?

For a predictor with m values and k groups, this paper determines the sample complexity for worst-case group families up to logarithmic factors. With random labels, testing whether the ordinary multicalibration error is zero or at least ε takes (√(m log k) + log k)/ε² samples if m ≤ 1/ε², while estimating it to accuracy ε takes (m + log k)/ε². For the swap multicalibration error, testing and estimation both take about m log k/ε² samples if k ≥ m^(1+c). If the auditor has unlabeled samples and chooses which of them to label, both errors can be tested with log k/ε² labels and estimated with an additional factor log²(1/ε), so that the number of predicted values no longer matters.

Keywords: multicalibration auditing, calibration testing, sample complexity, property testing, active testing
