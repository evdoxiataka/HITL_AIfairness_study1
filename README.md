# Human-in-the-loop Fairness: Integrating Stakeholder Feedback to Incorporate Fairness Perspectives in Responsible AI - USER STUDY 1
This repository contains the supplementary material for the paper: 

Taka E, Nakao Y, Sonoda R, Yokota T, Luo L, Stumpf S. *Human-in-the-loop Fairness: Integrating Stakeholder Feedback to Incorporate Fairness Perspectives in Responsible AI*. ACM Trans. Interact. Intell. Syst. (2026)

The repository containes:

- **The code of the AI model (XGboost)** used to collect feedback from real users with the aim of identifying and addressing fairness issues in AI-assisted loan application decisions. The code includes the preprocessing pipeline for the *Home Credit Default Risk* dataset (https://www.kaggle.com/competitions/home-credit-default-risk/data), model training procedures, and the preparation of the data shown to participants during the feedback collection process.
  
- **The analysis code**, including the methods used to integrate participants' feedback into the machine learning workflow and evaluate the resulting impact on model fairness and predictive performance.

- **The datasets collected from participants**, together with the scripts used for data processing, analysis, and visualisation.

The following sections provide an overview of the contents of this repository. 
## data/
This folder contains 4 sub-folders:

### HomeCreditDataset/
Before running any code, you must create this folder and download the following files from https://www.kaggle.com/competitions/home-credit-default-risk/data.

- **application_train.csv**: training set that includes the TARGET variable
- **application_test.csv**: test set that does not include the TARGET variable

### collected_data /
This folder contains the data collected during the user study, together with scripts for cleaning and preprocessing the data.
- **prolific_export_demographics.csv**: this file contains the participants' demographics export from Prolific
- **LOGS**: each pair of .csv and .log files corresponds to a single participant and is named using that participant's unique anonymised Prolific ID. The .log files contain records of participant interactions related to feature weights, while the .csv files contain a complete record of participants' interactions with the user interface. Specifically, the .csv files record the execution of the following callback functions:
    - select\_applications:  Select an application
    - select\_reject\_application: Give rating and weight (if desired)
    - apply\_refine\_search: Filter for an attribute
    - Click on Feature Combination Button: Select Feature Combination
    - Applications\_Prediction\_Confidence: Sort for prediction confidence
    - similar\_application: View Similar applications
    - Clicked-on-Causal-Graph-Node: Select Causal Graph Node.

### processed_data/
This folder contains processed datasets and scripts used for data cleaning and preprocessing.
- **feedback.ipynb**: Code for extracting participant feedback from log files, cleaning and preprocessing the data, and generating descriptive statistics on participants' interactions with the user interface.
- **demographics.ipynb**: Code for generating summary statistics on participants' demographic characteristics using demographic information collected through Prolific.

### results/
This folder contains all files generated during the analysis of the collected data. The contents are organised into subfolders according to the feedback integration and model retraining approach used.

## code/
This folder contains 3 sub-folders: 

### dataset_model/
This folder contains the code used for dataset preprocessing and machine learning model development. The notebooks should be executed in the order listed below.

1. **Data_Preprocessing.ipynb**: This notebook contains the code used to preprocess the *Home Credit Default Risk* dataset prior to model training.
2. **AI_Model_Training.ipynb**: This notebook contains the code used to train the AI model on the preprocessed dataset and generate predictions for the test set, consisting of the 1,000 loan applications presented to participants through the user interface.
3. **Data_CausalAnalysis.ipynb**: This notebook contains the code used to perform a causal analysis of the test set.
4. **TestSetInfo_Preparation.ipynb**: This notebook contains the code used to prepare the application-related information for the test set presented to participants through the user interface.
5. **EvaluationTestSetInfo.ipynb**: This notebook code for calculating base rates and other summary statistics for the test dataset used to evaluate the models.

### analysis/
This folder contains the code used for the analysis. The notebooks should be executed in the order listed below.

1. **FeedbackIntegration_Training.ipynb**: This notebook contains the code used to integrate participants' feedback into the machine learning workflow, retrain the AI model, and evaluate fairness and predictive performance before and after feedback integration. 
2. **FeedbackIntegration_Analysis.ipynb**: This notebook contains the code used to analyse the results of integrating participants' feedback into the machine learning model.
3. **biasMitigation_vs_HumanFeedback.ipynb**: This notebook contains the code for calculating fairness of the model afer applying a bias mitigation algorithm (aif360 reweighing (label massaging) preprocessing).

### utils/
This folder contains Python utility modules used throughout the project for model training, data processing, and analysis.
