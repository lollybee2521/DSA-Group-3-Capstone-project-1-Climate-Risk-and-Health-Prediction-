{
 "cells": [
  {
   "cell_type": "markdown",
   "id": "faf8cca8-b066-47e0-a182-1449b83dd892",
   "metadata": {},
   "source": [
    "\n",
    "Capstone Project Summary: Climate-Sensitive Mortality Prediction\n",
    "\n",
    "\n",
    "1. Problem Statement & Objective\n",
    "\n",
    "Climate variability—such as extreme heatwaves, wide diurnal temperature fluctuations, and heavy precipitation—drives significant increases in preventable mortality, particularly among vulnerable age groups and exposed geographic zones. The objective of this project was to build, validate, and compare machine learning models capable of predicting whether a recorded mortality event was climate-sensitive (is_climate_sensitive) using demographic, geographic, and meteorological data.\n",
    "\n",
    "2. Data & Feature Engineering\n",
    "\n",
    "• Dataset Overview: Analyzed 3,146 labeled training records with zero missing values and a natural class distribution of 65.1% climate-sensitive (1) and 34.9% non-climate-sensitive (0), alongside an unlabeled test set for final inference.\n",
    "• Feature Engineering: Dropped non-predictive unique identifiers (ID), converted deathdate into structured calendar components (death_year, death_month, death_day, death_dayofweek) to capture seasonal climate cycles, and engineered temperature_range (max_temperature - min_temperature) to quantify daily thermal stress. All transformations were applied identically to both training and test sets.\n",
    "\n",
    "3. Validation Strategy & Preprocessing\n",
    "\n",
    "• Leak-Free Cross-Validation: Implemented 5-Fold StratifiedGroupKFold grouped by year-month. Grouping by calendar month ensured that multiple deaths occurring during the same localized weather event remained within the same fold, eliminating meteorological autocorrelation leakage while preserving the 65/35 class ratio.\n",
    "• Leak-Free Pipelines: Wrapped StandardScaler (for numerical features) and OneHotEncoder (for categorical features zone, gender, and location) inside scikit-learn Pipeline objects fitted strictly within each training fold, while leveraging native categorical splitting for gradient-boosted trees.\n",
    "\n",
    "4. Model Comparison & Results\n",
    "\n",
    "Four models spanning three distinct machine learning families were evaluated across identical 5-fold splits:\n",
    "\n",
    "Model\tFamily\tTrain AUC\tVal AUC\tLog Loss\tF1 Score\tAccuracy\n",
    "LightGBM\n",
    "\tGradient Boosting\t0.9156\t0.8119\t0.4907\t0.7942\t0.7282\n",
    "HistGradientBoosting\n",
    "\tGradient Boosting\t0.9158\t0.8102\t0.4931\t0.7965\t0.7320\n",
    "Random Forest\n",
    "\tBagging Ensemble\t0.8650\t0.8089\t0.5491\t0.8081\t0.7080\n",
    "Logistic Regression\n",
    "\tLinear Baseline\t0.8113\t0.7997\t0.5172\t0.8164\t0.7427\n",
    "\n",
    "\n",
    "5. Final Inference & Business Impact\n",
    "\n",
    "• Winning Model: LightGBM achieved the highest validation discrimination (Val AUC = 0.8119) and lowest probability calibration error (Log Loss = 0.4907), proving that non-linear interactions between temperature extremes, age, and geographic location improve predictive accuracy over linear baselines.\n",
    "• Test Set Generalization: Retrained on 100% of the training data, LightGBM generated well-calibrated probabilities and balanced predictions on the unseen test set (74.17% positive vs. 25.83% negative, saved to capstone_predictions.csv), closely mirroring historical patterns.\n",
    "• Public Health Value: This framework enables public health authorities to automate climate-mortality surveillance, flag high-risk weather windows, and prioritize protective interventions for vulnerable populations and regions.\n"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "bb63fc58-fd0f-4732-9912-718e253337a9",
   "metadata": {},
   "outputs": [],
   "source": []
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3 (ipykernel)",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.14.6"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}

## 📚 References

### Climate Change & Public Health Domain Context
1. **World Health Organization (WHO).** (2023). *Climate change and health: Fact sheet*. Available at: [WHO Climate Change and Health](https://www.who.int/news-room/fact-sheets/detail/climate-change-and-health)
2. **Intergovernmental Panel on Climate Change (IPCC).** (2022). *Climate Change 2022: Impacts, Adaptation and Vulnerability – Health Fact Sheet (AR6 WGII)*. Available at: [IPCC AR6 Health Fact Sheet](https://www.ipcc.ch/report/ar6/wg2/downloads/outreach/IPCC_AR6_WGII_FactSheet_Health.pdf)
3. **Rolnick, D., Donti, P. L., Kaack, L. H., Kochanski, K., Lacoste, A., Sankaran, K., ... & Bengio, Y.** (2019). *Tackling climate change with machine learning*. arXiv preprint arXiv:1906.05433. Available at: [arXiv:1906.05433](https://arxiv.org)

### Machine Learning Algorithms & Methodology
4. **Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T. Y.** (2017). *LightGBM: A Highly Efficient Gradient Boosting Decision Tree*. Advances in Neural Information Processing Systems 30 (NIPS 2017), 3146–3154. Available at: [NeurIPS 2017 LightGBM Paper](https://papers.nips.cc/paper/6907-lightgbm-a-highly-efficient-gradient-boosting-decision-tree)
5. **Breiman, L.** (2001). *Random Forests*. Machine Learning, 45(1), 5–32. Available at: [Springer Random Forests](https://springer.com)
6. **Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., ... & Duchesnay, É.** (2011). *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research, 12, 2825–2830. Available at: [JMLR Scikit-learn Paper](https://jmlr.org/papers/v12/pedregosa11a.html)

### Software Libraries & Technical Documentation
7. **LightGBM Documentation.** *Microsoft LightGBM Python API & Parameters*. Available at: [LightGBM Official Docs](https://lightgbm.readthedocs.io/en/latest/)
8. **Scikit-learn Documentation.** *StratifiedGroupKFold, Pipeline, ColumnTransformer, HistGradientBoostingClassifier, and Model Evaluation Metrics*. Available at: [Scikit-learn User Guide](https://scikit-learn.org)
9. **Pandas & NumPy Documentation.** *Data Manipulation and Time-Series Feature Extraction in Python*. Available at: [Pandas Official Docs](https://pydata.org)
