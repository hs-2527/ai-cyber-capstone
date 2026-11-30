# Mini AI Cybersecurity Assistant

**Course:** ENSP355 -- AI in Cyber Security Lab\
**University:** K.R. Mangalam University\
**Programme:** B.Sc. Cyber Security\
**Academic Session:** 2026--27\
**Student:** Harshit\
**Project Platform:** Google Colab\
**Language:** Python

## Project Overview

The **Mini AI Cybersecurity Assistant** is an educational prototype that
combines rule-based threat detection, a Decision Tree classifier, and a
small neural network to analyse a sample message and login-activity
record.

The assistant checks message text for possible phishing, malware, and
ransomware indicators. It also analyses numeric login features to
classify activity as **Normal** or **Suspicious**. The system combines
the outputs, explains relevant signals, masks sensitive identifiers,
assigns a risk level, and recommends a safe next step with human review
where required.

> This project is intended for learning and decision support using
> synthetic or sanitized data. It is not an autonomous security product.

## Problem Statement

Develop a guided Google Colab notebook that:

-   Accepts one sample message and one login-activity record.
-   Checks suspicious message keywords associated with phishing,
    malware, and ransomware.
-   Cleans data and masks email addresses, IP addresses, and account
    IDs.
-   Uses a Decision Tree to predict Normal or Suspicious login activity.
-   Runs a small neural network and compares its prediction.
-   Explains results using matched keywords, feature importance, and
    numeric signals.
-   Assigns Low, Medium, or High risk and recommends a safe action.
-   Requests human review for High-risk, conflicting, or low-confidence
    results.

## Objectives

-   Recognize common cyber threats and explain the role of AI.
-   Prepare and anonymize message and login-activity data.
-   Implement a transparent rule-based detector.
-   Train and evaluate a supervised Decision Tree model.
-   Run a small neural network and compare model outputs.
-   Explain predictions and display risk information.
-   Apply privacy, responsible-use, and human-review controls.

## System Workflow

1.  **Input and Privacy:** Receive the sample message and login record;
    clean data and mask identifiers.
2.  **Rule-Based Detection:** Match message text against threat-related
    keywords and return a category, matched terms, and score.
3.  **Decision Tree:** Analyse four numeric login features and predict
    Normal or Suspicious with confidence.
4.  **Neural Network:** Process scaled numeric features and return a
    prediction probability.
5.  **Explanation:** Present matched keywords, feature importance,
    thresholds, and numeric reasons.
6.  **Response:** Combine module results, assign risk, recommend a safe
    action, and determine whether human review is needed.

## Technologies Used

  -----------------------------------------------------------------------
  Technology                          Purpose
  ----------------------------------- -----------------------------------
  Python                              Main programming language

  Google Colab                        Notebook environment for
                                      implementation and demonstration

  Pandas                              Data loading, inspection, cleaning,
                                      and tabular processing

  Scikit-learn                        Decision Tree, preprocessing,
                                      scaling, and model evaluation

  TensorFlow / Keras                  Small neural-network implementation

  Matplotlib                          Risk/category and
                                      feature-importance charts
  -----------------------------------------------------------------------

## Login-Activity Features

The numeric model input described in the lab assignment includes:

  Feature           Description
  ----------------- ---------------------------------------------
  `failed_logins`   Number of failed login attempts
  `login_hour`      Hour at which the login occurred
  `new_device`      Indicator showing whether the device is new
  `download_mb`     Amount of data downloaded in megabytes

The Decision Tree uses these features to predict **Normal** or
**Suspicious**. The neural network receives scaled numeric features. Its
output is interpreted using a threshold of 0.50, as described in the lab
blueprint.

## Required Demonstration Scenarios

  -----------------------------------------------------------------------
  No.                     Test scenario           Expected interpretation
  ----------------------- ----------------------- -----------------------
  1                       Normal message and      Low risk; human review
                          normal login            usually not required

  2                       Urgent                  Phishing indicator;
                          account-verification    Medium/High risk
                          message                 

  3                       Repeated failed logins  Suspicious numeric
                          on a new device         result; High risk

  4                       Large download at an    Alert should include a
                          unusual time            numeric explanation

  5                       Conflicting or          Human Review = Yes
                          low-confidence result   
  -----------------------------------------------------------------------

Actual predictions and measured model metrics should be taken from the
executed notebook.

## Project Deliverables

The completed project is expected to include:

-   Executed Google Colab notebook with outputs visible.
-   Two supplied CSV files and one final combined result table.
-   Risk/category chart.
-   Feature-importance chart.
-   Results for all five demonstration scenarios.
-   Project report with workflow, screenshots, observations,
    limitations, privacy note, and conclusion.
-   Five-slide presentation for a short live demonstration.
-   Responsible-use and human-review checklist.

## Repository Structure

A suggested GitHub repository structure is:

``` text
Mini-AI-Cybersecurity-Assistant/
│
├── README.md
├── Harshit_AI_Cybersecurity_Capstone_Report.pdf
├── notebook/
│   └── Mini_AI_Cybersecurity_Assistant.ipynb
│
├── data/
│   ├── login_activity.csv
│   └── messages.csv
│
├── results/
│   ├── combined_results.csv
│   └── charts/
│       ├── risk_category_chart.png
│       └── feature_importance_chart.png
│
└── screenshots/
    ├── dataset_and_privacy.png
    ├── rule_detector.png
    ├── decision_tree_results.png
    ├── neural_network_results.png
    └── integrated_output.png
```

**Note:** The structure above is a suggested organization. Keep only the
files that are actually part of your repository and update filenames to
match your uploaded files.

## Privacy and Responsible Use

-   Use only the supplied synthetic or sanitized datasets.
-   Do not include real personal or institutional confidential
    information.
-   Mask email addresses, IP addresses, and account IDs in screenshots
    and exported files.
-   Do not open suspicious links, execute malware, scan networks, or
    test live accounts for this classroom exercise.
-   Treat model predictions as decision support, not proof of an
    incident.
-   High-risk, conflicting, or low-confidence results must be checked by
    an authorized human before action is taken.

## Limitations

-   This is a small educational prototype and may not generalize to
    real-world enterprise environments.
-   Keyword-based detection can miss new or disguised threats and may
    flag harmless messages.
-   Model performance depends on the quality, size, and
    representativeness of the supplied data.
-   Accuracy alone is not sufficient; false positives and false
    negatives should also be considered.
-   The assistant does not independently block accounts, remove malware,
    or perform incident response.

## How to Run

1.  Open the project notebook in Google Colab.
2.  Upload or connect the supplied synthetic/sanitized CSV files as
    required by the notebook.
3.  Run the notebook cells in order.
4.  Review the rule detector, Decision Tree, and neural-network outputs.
5.  Execute all five demonstration scenarios.
6.  Save the combined result table and required charts.
7.  Verify that identifiers are masked before sharing notebook outputs
    or screenshots.

> The exact notebook filename, CSV filenames, and execution steps should
> be adjusted to match the final implementation in this repository.

## References

-   K.R. Mangalam University, **ENSP355 -- AI in Cyber Security Lab
    Manual**, Academic Session 2026--27, Capstone section.
-   [Python Documentation](https://docs.python.org/3/)
-   [Pandas Documentation](https://pandas.pydata.org/docs/)
-   [Scikit-learn Documentation](https://scikit-learn.org/stable/)
-   [TensorFlow Documentation](https://www.tensorflow.org/)
-   [Keras Documentation](https://keras.io/)
-   [Matplotlib Documentation](https://matplotlib.org/stable/)
-   [Google Colab](https://colab.research.google.com/)

------------------------------------------------------------------------

**Developed by Harshit**\
B.Sc. Cyber Security \| K.R. Mangalam University
