# DS3000 Project – Group 10: Phishing Website Detection
*NOTE: PLEASE CHECK COMMITTED CODE FOR IN-LINE COMMENTS OF GROUP MEMBERS' INDIVIDUAL CONTRIBUTIONS/COMMITS THROUGHOUT THE PROJECT*

# Problem
The problem this project focuses on is identifying phishing websites.

# Dataset/source
The data was downloaded as a .csv file from OpenML (https://www.openml.org/d/46963), where website classification is labeled as follows: -1 = phishing, 0 = suspicious, 1 = legit. The OpenML link may not work, in that case, the dataset can be accessed from the UCI Machine Learning Repository, linked below. The dataset is also in this repo, at `data/website_phishing.csv`.

Source: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301
Also available on OpenML: https://www.openml.org/d/46963
License: CC BY 4.0

# Setup
- Runs directly in Google Colab (Python 3).
- Libraries: numpy, pandas, scikit-learn, matplotlib, seaborn, joblib (all preinstalled in Colab). Versions are documented in `requirements.txt`.

# Data placement
No data download is needed. The dataset is already in this repo at `data/website_phishing.csv`, and the notebook reads it with a relative path.

# Exact run order
Open `DS3000_Project_Group10.ipynb` in Google Colab and select Runtime --> Run all. It executes in this order:
 
1. **Setup:** starts the timer, clones the repo, imports libraries, loads the CSV
2. **Problem and data:** data inspection + cleaning, exact target, exploratory figures
3. **Evaluation contract:** train/validation/test split, scaler, baseline
4. **Model development:** Logistic Regression, KNN, Random Forest, Gradient Boosting, MLP
5. **HPO and selection:** HPO, trials table, comparison table, final model selection
6. **Seed stability analysis and checkpoint:** saves `final_model.joblib`
7. **Final test:** loads `final_model.joblib` and evaluates the test set once
8. **Additional analysis:** robustness evidence, limitations, failure regime
9. **Total runtime printout** and library versions
10. **Smoke test:** reloads `final_model.joblib` and confirms it reproduces the Table 5 result
11. **Next steps**

# Expected runtime
Expected runtime is approximately 1min 11seconds. 

# Final commit
06a88cb61b99314085b7dfe02f20c2385a487ee4
