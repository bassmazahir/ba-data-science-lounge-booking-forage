# ba-data-science-lounge-booking-forage

Virtual job simulation project completed on Forage (*British Airways – Data Science Job Simulation*, December 2026). This is an educational simulation, not a client engagement or employment role.

## Overview

- **Task 1 – Lounge Eligibility Modeling (ba_lounge_eligibility.ipynb):** Built a reusable lookup table grouping Heathrow Terminal 3 departures by haul length, route profile (business vs. leisure), and departure time window across Tier 1, Tier 2, and Tier 3 eligibility shares, paired with modeling assumptions using openpyxl.
- **Task 2 – Customer Buying Behaviour (ba_customer_booking_rf.ipynb):** Engineered is_weekend and lead_per_stay features, evaluated a balanced RandomForestClassifier with 5-fold stratified cross-validation (ROC-AUC: 0.7696), plotted the top 10 predictive features, and generated an executive summary slide via python-pptx.

## Files Included

- ba_lounge_eligibility.ipynb — Google Colab notebook generating the Heathrow T3 lookup table and justification sheet.
- ba_customer_booking_rf.ipynb — Google Colab notebook for feature engineering, cross-validation, feature importance plotting, and slide export.
- feature_importance.png — Bar chart of the top 10 Random Forest predictors.

Original Forage datasets, templates, and the personal completion certificate are intentionally excluded.
