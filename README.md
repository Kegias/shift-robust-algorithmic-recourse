# Shift-Robust Algorithmic Recourse under Causal Distribution Shift

## Overview

This project studies whether algorithmic recourse remains reliable when the data-generating environment changes. In many high-stakes decision systems, such as loan approval, a rejected applicant may receive a counterfactual recommendation such as increasing income, reducing debt, or improving credit score. However, if the decision model, economic conditions, or underlying causal relationships shift over time, a recourse action that was valid at one point may fail later.

This project builds a synthetic credit-decision pipeline to evaluate the post-shift validity of algorithmic recourse and compares standard recourse with a more robust margin-based recourse strategy.

---

## Motivation

Counterfactual recourse is often presented as a way to make automated decisions actionable. However, standard recourse methods typically assume that the decision environment is stable. In real-world settings, this assumption may not hold. Models are retrained, populations change, credit policies shift, and feature relationships may evolve.

The central question of this project is:

> If a rejected applicant follows a recommended recourse action today, will that action still remain valid after distribution shift?

This project explores that question through controlled simulations of distribution shift, robustness evaluation, and group-level recourse validity analysis.

---

## Project Goals

The project aims to:

1. Train a baseline loan approval model.
2. Generate counterfactual recourse actions for rejected applicants.
3. Simulate future distribution and concept shifts.
4. Evaluate whether standard recourse actions remain valid after shift.
5. Compare standard recourse with robust recourse.
6. Measure the cost-validity trade-off of robust recourse.
7. Analyze group-level disparities in post-shift recourse validity.

---

## Methodology

### 1. Synthetic Loan Approval Data

A synthetic credit-decision dataset was generated with the following features:

- Income
- Debt
- Debt-to-income ratio
- Credit score
- Employment years
- Age
- Group membership
- Approval label

The approval label was generated using a rule-based scoring function with noise, allowing controlled experiments on decision boundaries and future shifts.

---

### 2. Baseline Decision Model

A logistic regression classifier was trained to predict loan approval. The model serves as the original decision system at time `t`.

Rejected applicants were selected from the test set for recourse generation.

---

### 3. Standard Algorithmic Recourse

For each rejected applicant, the project searches for the lowest-cost actionable change that flips the model decision from rejected to approved.

Allowed actions:

- Increase income
- Reduce debt
- Increase credit score
- Increase employment years

Immutable features:

- Age
- Group membership

The recourse cost is computed as a normalized intervention cost over the actionable features.

---

### 4. Distribution Shift Simulation

A shifted future approval rule was created to simulate a stricter future lending environment. Under this shift:

- Debt-to-income ratio becomes more important.
- Credit score becomes more important.
- Income becomes slightly less influential.
- Employment years become slightly less influential.
- Group-related penalty may increase.

This allows evaluation of whether recourse actions generated under the original environment remain valid after the environment changes.

---

### 5. Robust Recourse

Standard recourse often finds the minimum action needed to barely cross the decision boundary. This can make it fragile under distribution shift.

To address this, robust recourse was implemented by requiring a stronger approval probability margin. Instead of merely flipping the prediction to approved, robust recourse searches for actions that achieve a higher approval probability.

This creates a trade-off:

- Standard recourse is cheaper but more fragile.
- Robust recourse is costlier but more stable under shift.

---

### 6. Shift Strength Experiments

The project evaluates recourse validity across multiple shift strengths:

- No shift
- Mild shift
- Moderate shift
- Strong shift
- Severe shift

This tests how quickly standard and robust recourse degrade as the future decision environment moves away from the original one.

---

### 7. Group-Level Fairness Analysis

Post-shift recourse validity was also evaluated separately across groups. This tests whether one group loses recourse validity faster than another under distribution shift.

The project measures:

- Standard recourse validity by group
- Robust recourse validity by group
- Group disparity in recourse validity
- Robustness gain across groups

---

## Key Results

The project demonstrates that standard recourse can be fragile under distribution shift. Actions that successfully flip a decision before shift may no longer lead to approval after the decision environment changes.

Robust recourse improves post-shift validity by requiring a stronger approval margin, but this comes at the cost of larger interventions.

The results highlight a central trade-off in trustworthy AI:

> Recourse should not only be valid at the time it is generated, but should remain reliable under plausible future shifts.

---

## Figures

### Standard vs Robust Recourse Validity

![Standard vs Robust Validity](figures/standard_vs_robust_validity.png)

---

### Cost Trade-off

![Cost Trade-off](figures/cost_tradeoff.png)

---

### Validity under Increasing Shift

![Validity under Shift](figures/validity_under_shift.png)

---

### Robustness Gain

![Robustness Gain](figures/robustness_gain.png)

---

### Group Disparity under Shift

![Group Disparity](figures/group_disparity_under_shift.png)

---

## Repository Structure

```text
.
├── README.md
├── requirements.txt
├── notebook/
│   └── Shift_Robust_Algorithmic_Recourse_under_Causal_Distribution_Shift.ipynb
├── results/
│   ├── cost_comparison.csv
│   ├── group_disparity_results.csv
│   ├── group_shift_results.csv
│   ├── robust_recourse_results.csv
│   ├── shift_strength_results.csv
│   ├── standard_recourse_results.csv
│   └── validity_comparison.csv
└── figures/
    ├── cost_tradeoff.png
    ├── group_disparity_under_shift.png
    ├── robustness_gain.png
    ├── standard_vs_robust_validity.png
    └── validity_under_shift.png