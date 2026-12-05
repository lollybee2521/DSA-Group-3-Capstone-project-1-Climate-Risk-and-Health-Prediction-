   # Climate-Sensitive Mortality Prediction

A machine learning capstone project predicting whether mortality events are climate-sensitive using demographic, geographic, and meteorological data.

---

## 1. Problem Statement & Objective
Quantifies and predicts climate-driven mortality using machine learning models trained on demographic and weather data.

## 2. Data & Feature Engineering
* **Dataset:** Labeled training records and an unlabeled test set.
* **Engineering:** Removed unnecessary identifiers, processed dates into calendar components, and engineered thermal stress features.

## 3. Validation Strategy & Preprocessing
* **Cross-Validation:** Stratified grouped cross-validation to prevent data leakage.
* **Pipelines:** Leak-free preprocessing pipelines with scaling and encoding.

## 4. Model Comparison & Results
Includes evaluations across LightGBM, HistGradientBoosting, Random Forest, and Logistic Regression models.

## 5. Final Inference & Business Impact
* **Winning Model:** LightGBM led validation performance.
* **Public Health Value:** Automates climate-mortality surveillance and early risk identification.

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
