# Applying Bayes' Theorem to Real Data

A student project that shows, step by step and in simple Python, how **Bayes' theorem** works on two real datasets. Everything is computed by counting and averaging, then plugging the numbers into the formula.

```
P(A | B) = P(B | A) × P(A) / P(B)
 posterior = likelihood × prior / evidence
```

## Repository content

```
.
├── bayes_full_report.html         # Full report: explanations, charts and the Python source code
├── weight-height-bmi.csv          # Dataset for Part 1
└── UNSW_NB15_testing-set.csv      # Dataset for Part 2
```

Download `bayes_full_report.html` and open it in any browser. It contains the full Python source code of both parts at the end of each part.

## Case studies

### Part 1: Height, weight and BMI (`weight-height-bmi.csv`, 10,000 people)

- **Categorical Bayes:** how knowing a person's gender changes the probability of each BMI category, for example `P(Obesity | Male) = 5.1%`. The result matches direct counting exactly.
- **Gaussian Naive Bayes:** predicts gender from height and weight, built from scratch with an 80/20 train/test split.

| Features | Accuracy |
|---|---|
| Height only | 83.7% |
| Weight only | 91.5% |
| Height + Weight | 89.4% |

Weight alone beats both together because height and weight are correlated, which breaks the "naive" independence assumption.

### Part 2: Network attack detection (`UNSW_NB15_testing-set.csv`, 82,332 connections)

- **One clue:** `P(Attack | service)`, for example `P(Attack | dns) = 85.6%`.
- **Naive Bayes:** combines categorical clues (`service`, `state`) and numeric clues (`dur`, `sbytes`, `dbytes`, `sttl`) with Laplace smoothing.
  It reaches about **75.6% accuracy** (baseline of always guessing "Attack": 55.1%), with 86.2% precision and 66.6% recall.
- **Base-rate effect:** a simple alarm (`sttl >= 200`) is right 72.2% of the time here, but only about 2.1% of the time if attacks were 1% of traffic.

## Running the code

The Python code is in the "Python source code" section of each part of the report.

1. Install the requirements (Python 3.9+):
   ```bash
   pip install pandas numpy matplotlib
   ```
2. Copy the code of a part into a file (for example `analysis.py`) and save it in the same folder as the CSV files.
3. Run it:
   ```bash
   python analysis.py
   ```

The random split uses a fixed seed (`42`), so the results are reproducible.

## How the code works

Each script follows the same four steps:

1. **Load** the data and compute the **prior** `P(class)`.
2. **Categorical Bayes:** compute likelihood and evidence, apply the formula, and check the result against direct counting.
3. **Naive Bayes:** learn the class statistics on the training set (counts with Laplace smoothing for categories, mean and standard deviation for numbers), then compute posteriors on the test set.
4. **Plot** the charts used in the report.

## Datasets

- `weight-height-bmi.csv`: columns `Gender`, `Height` (m), `Weight` (kg), `BMI` (category).
- `UNSW_NB15_testing-set.csv`: the testing set of the UNSW-NB15 network intrusion dataset, created by UNSW Canberra.

## Limitations

- Naive Bayes assumes the features are independent given the class. This is only approximately true here.
- Numeric features are modelled as bell curves (Gaussian), which is an approximation.
- The UNSW-NB15 testing set has far more attacks (55%) than real networks, so the accuracy numbers do not transfer directly to real-world traffic.
