## NOTE: PLEASE CHECK COMMITTED CODE FOR IN-LINE COMMENTS OF GROUP MEMBERS' INDIVIDUAL CONTRIBUTIONS/COMMITS THROUGHOUT THE PROJECT

# Problem
This problem this project focuses on is identifying phishing websites. The dataset used is from OpenML (https://www.openml.org/d/46963), where website classification is stored in binary; -1 = phishing, 0 = suspicious, 1 = legit. 

# Dataset/source
The data was downloaded as a .csv file from OpenML, and mounted in Google Drive and read through Pandas. 

# Setup
- Runs directly in Google Colab (Python 3).
- Libraries: numpy, pandas, scikit-learn, matplotlib, seaborn, joblib (all preinstalled in Colab). Versions are pinned in `requirements.txt`.

# Data placement
1. Download the dataset from OpenML as a .csv --> https://www.openml.org/d/46963
2. Rename it `website_phishing.csv`.
3. Upload it to Google Drive at `MyDrive/MLProject/website_phishing.csv`.
4. When prompted, allow the notebook to be mounted to your Google Drive.

# Exact run order
1. Setup: starts the timer, mounts Drive, imports libraries, loads the CSV
2. Problem and data: Data inspection + cleaning, exact target, exploratory figures
3. Evaluation contract: Split training and test data, scaler, baseline
4. Model development: LR, KNN, RF, Gradient Boosting, MLP
5. HPO and selection: HPO, trials table, comparison table, final model selection
6. Seed stability analysis and checkpoint: saves `final_model.joblib`
7. Final test: loads `final_model.joblib` and evaluates the test set once
8. Additional analysis: robustness evidence, limitations, failure regime, next steps
9. Total runtime printout

# Expected runtime
Expected runtime is approximately 2min 12seconds. 