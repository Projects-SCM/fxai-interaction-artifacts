# Experimental Artifacts for Interaction-Based Functional Explainability (fXAI)

## Overview

This repository contains experimental artifacts generated as part of ongoing research on
functional explainability in machine learning systems. The work explores the hypothesis that
explanations can emerge from **model behavior and interaction patterns**, rather than from
direct inspection of internal model parameters (e.g., gradients, saliency maps, or attribution
scores).

The materials here support a **system-level view of explainability**, where explanatory
structure is derived from how multiple models behave, agree, disagree, and form consistent
patterns across inputs.

This repository is intended as an **artifact archive**, not a full implementation of the
proposed framework.

---

## Scope and Intent

The contents of this repository are limited to:

- Input data used in the experimental setting
- Behavioral outputs produced by multiple independently trained models
- Derived symbolic and statistical artifacts capturing agreement, feature-level patterns,
  and recurrent structures

The procedural mechanism that generates these artifacts (i.e., how model interactions are
orchestrated and how patterns are extracted) is **not disclosed here**. A formal description,
theoretical grounding, and evaluation of the interaction procedure are presented in a
separate manuscript currently under review.

Accordingly, this repository should be read as **evidence of system behavior**, not as a
disclosure of method.

---

## Repository Contents (How to Read the Files)

### Dataset

- **diabetes.csv**  
  This file contains the dataset used to elicit model behaviors. It serves as the shared
  input substrate across models.

---

### Model Behavioral Outputs

- **final_dataset_with_predictions.csv**  
- **final_combined_predictions.csv**

These files record model outputs across the dataset. They represent observable system
behavior and form the basis for downstream analysis of interaction effects.

---

### Agreement and Interaction Artifacts

- **model_agreement_rules.csv**  
- **frequent_model_patterns.csv**

These artifacts capture structured regularities that emerge when comparing model behaviors,
including agreement, disagreement, and recurring cross-model patterns.

---

### Feature-Level Explanation Artifacts

- **model_feature_rules.csv**

This file contains feature-level symbolic structures derived from behavioral patterns.

These structures are treated as **explanatory artifacts**, not as internal model attributions.

---

## Interpretive Guidance

- To examine system behavior, start with the prediction files.
- To examine interaction effects, consult the agreement and pattern files.
- To examine explanation-relevant structure, focus on the rule-based artifacts.

Explanations, in this work, are not identified with any single model, parameter, or gradient.
They are instead understood as **functional structures that emerge at the system level**.

---

## Limitations and Boundaries

- This repository does not contain executable code.
- This repository does not specify or formalize the interaction procedure.
- This repository does not claim completeness, optimality, or production readiness.

The materials are intentionally scoped to avoid premature disclosure of unpublished methods
while enabling transparency around experimental outcomes.

---

## Status

The artifacts in this repository correspond to ongoing research. Portions of the underlying
methodology are described in manuscripts and grant proposals that are currently under review.
Public release of additional details will follow the appropriate publication milestones.
