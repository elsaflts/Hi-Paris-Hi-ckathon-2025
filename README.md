# Mood2Math

**Spotting student wellbeing risks before they show up in the grades.**

Mood2Math is a prototype early-warning tool for high schools, built by a team of six at the **Hi!ckathon 2025**, the AI hackathon organised by [Hi! PARIS](https://www.hi-paris.fr/) (Institut Polytechnique de Paris × HEC Paris). The theme was education, with a focus on mental health and wellbeing.

A short questionnaire is turned into five wellbeing scores, a traffic-light risk level, and an alert sent to the member of staff best placed to help.

![Radar charts of three simulated student profiles: low, moderate and critical risk](assets/radar-profiles.png)

*Three simulated student profiles as the tool displays them: low, moderate and critical risk.*

## Why

Stress, bullying, screen addiction or a difficult situation at home usually become visible to a school only after a student's results have dropped. The platforms French high schools already use (Pronote, École Directe) track grades and attendance, not wellbeing, and support depends on students coming forward on their own.

Mood2Math gives schools a structured way to notice earlier, and to know who should step in.

## How it works

```mermaid
flowchart LR
    Q[Short questionnaire] --> S[Five pillar scores<br/>0 to 100]
    S --> T{Threshold rules}
    T -->|Green| G[Safe zone]
    T -->|Orange or Red| A[Alert routed to<br/>the right staff]
```

**1. Scoring.** Each question belongs to one of five pillars and carries a weight; the weights within a pillar add up to 100. An answer that signals a difficulty adds its weight to the pillar, so every pillar ends up with a score between 0 and 100. The questions are taken from the PISA student questionnaire (six per pillar, listed in the [report](Deliverable_2.pdf)).

**2. Risk level.** Fixed thresholds turn the five scores into one colour, so staff can always see why a student was flagged.

| Level | Rule |
| --- | --- |
| 🟢 Green | Fewer than two pillars above 40 |
| 🟠 Orange | More than two pillars above 40 |
| 🔴 Red | At least one pillar above 70 and at least two above 40 |

**3. Routing.** Each pillar is tied to the person who can act on it.

| Pillar | Alert goes to |
| --- | --- |
| Stress | Psychologist |
| Bullying | Dean, psychologist or nurse |
| Home environment | Student welfare office (*vie scolaire*) |
| Teacher relationship | Class council or teaching team |
| Digital addiction | Psychologist or nurse |

## The model behind it

The tool is backed by our work on the hackathon's data challenge: predicting a student's math score from PISA-style survey data, evaluated on RMSE.

| | |
| --- | --- |
| Training set | 1,172,086 students, 307 columns |
| Test set | 586,044 students |
| Models | XGBoost, CatBoost and LightGBM, tuned with Optuna |
| Validation | 20% hold-out, stratified on the target |
| Tuned XGBoost | R² ≈ 0.78 on the hold-out set |

What the notebook does:

- drops columns that are mostly missing in the test set, and the lowest-variance features
- imputes with the median (numeric) or the most frequent value (categorical)
- adds five aggregate features, such as average reading and science scores
- removes one feature from each highly correlated pair
- tunes the gradient-boosting models and blends their predictions

Looking at what drove the predictions, we found that wellbeing-related answers (math self-confidence, test anxiety, sense of belonging) carried signal alongside the usual drivers such as prior achievement and study time. That link between wellbeing and results is the reason the tool is built around five wellbeing pillars. Details are in section 3 of the [report](Deliverable_2.pdf).

## In this repository

| File | What it is |
| --- | --- |
| [final_solution.ipynb](final_solution.ipynb) | Math-score prediction notebook. [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/elsaflts/Hi-Paris-Hi-ckathon-2025/blob/main/final_solution.ipynb) |
| [Deliverable_2.pdf](Deliverable_2.pdf) | Four-page report: product, business case and method |
| [pitch.mp4](pitch.mp4) | Our pitch video |

To run the notebook you need the hackathon's `X_train.csv`, `X_test.csv` and `y_train.csv`, which are not redistributed here, and:

```bash
pip install pandas numpy scikit-learn xgboost lightgbm catboost optuna matplotlib seaborn
```

## Business case

Mood2Math is designed as a web tool that plugs into a school's existing digital workspace (ENT), with no hardware and little training. We priced it like the platforms schools already pay for: an annual licence of about €1,000 per school, with regional contracts to equip every high school in an *académie*.

## Status

This is a hackathon prototype. The profiles shown above are simulated, and the weights and thresholds were set by the team: they would need to be validated with school health professionals before any real use.

## Team

Charles Husson, Atef Bouzid, Sana Hagaza, Ahmed Maalej, Laura Oliveira and Elsa Felts, students at Télécom Paris, Télécom SudParis, École polytechnique and HEC Paris.
