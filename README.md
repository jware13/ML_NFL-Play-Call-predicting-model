# ML_NFL-Play-Call-predicting-model
# Predicting NFL Play Calls: Run vs. Pass

ITCS 3156 Introduction to Machine Learning final project, by Jacob Ware.

Predicts whether an NFL offense will **pass or run** using only information known before the snap (down, distance, field position, game clock, score, formation, timeouts).

## Data
[nflverse](https://github.com/nflverse/nflverse-data) play-by-play data, 2022–2024 NFL regular seasons: 100,820 run/pass plays, 12 features. The notebook downloads the data automatically, and a cleaned copy is saved in `data/`.

## Models
- Logistic regression (written from scratch with gradient descent)
- Random forest
- Gaussian Naive Bayes and KNN (comparisons)

Trained on 2022–2023, tested on 2024.

## Results
| Model | Test accuracy |
| --- | --- |
| Baseline (always pass) | 57.2% |
| Logistic regression | 69.9% |
| Random forest | **71.3%** |
| Naive Bayes | 68.2% |
| KNN (k = 100) | 70.5% |

## How to run
```bash
git clone https://github.com/jware13/ML_NFL-Play-Call-predicting-model.git
cd ML_NFL-Play-Call-predicting-model
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```


## Files
- `nfl_run_pass.ipynb`: full pipeline (data, EDA, models, evaluation)
- `data/`: cleaned dataset
- `figures/`: all plots used in the report
- `requirements.txt`: Python packages
