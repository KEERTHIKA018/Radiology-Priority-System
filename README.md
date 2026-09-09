Explainable Radiology Worklist Prioritisation System

Review 1 – 35% Project Progress

📌 Project Overview

The Explainable Radiology Worklist Prioritisation System is a software project designed to help prioritise radiology referrals based on available referral and patient-related information.

The project focuses on developing an initial prioritisation workflow that can categorise referrals into different priority levels and provide understandable reasons for the assigned priority.

This repository represents the first review stage with approximately 35% project completion.

⸻

🎯 Problem Statement

Radiology departments may receive a large number of referrals that need to be reviewed and processed. Manually identifying which referrals require higher priority can be time-consuming.

This project aims to develop a system that can analyse referral information and assign an appropriate priority level, helping create a more organised radiology worklist.

⸻

🎯 Objectives

The main objectives of the project are:

* Prepare and analyse radiology referral data.
* Clean and preprocess the available dataset.
* Explore important attributes related to referral prioritisation.
* Develop an initial priority classification approach.
* Categorise referrals into priority levels.
* Provide understandable reasons for the assigned priority.
* Develop an initial prototype for demonstrating the prioritisation workflow.
* Prepare the foundation for future machine-learning-based prioritisation.

⸻

🛠️ Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Streamlit
* Joblib

⸻

📂 Project Structure

Radiology-Referral-Priority-System/
│
├── README.md
│
├── notebooks/
│   └── Radiology_Priority_Analysis_35_Percent.ipynb
│
├── data/
│   └── radiology_referrals_cleaned.csv
│
├── src/
│   ├── priority_engine.py
│   └── app.py
│
├── requirements.txt
│
└── docs/
    └── REVIEW_1_REPORT.md

⸻

✅ Work Completed – Review 1

Approximately 35% of the project has been completed for Review 1.

1. Problem Identification

The project problem and requirement for prioritising radiology referrals were identified.

2. Dataset Preparation

A radiology referral dataset was prepared for analysis and development.

The dataset is used to understand referral-related attributes and build the initial prioritisation workflow.

3. Data Preprocessing

Initial data preparation and cleaning activities were performed to make the dataset suitable for analysis.

The preprocessing stage includes activities such as:

* Checking the dataset structure
* Understanding data types
* Identifying missing values
* Removing/handling duplicate records where required
* Preparing relevant attributes for analysis

4. Exploratory Data Analysis

Initial exploratory analysis was performed using Python-based data analysis and visualisation libraries.

The analysis helps understand:

* Referral characteristics
* Distribution of important attributes
* Relationships between relevant variables
* Potential factors that can contribute to prioritisation

5. Initial Priority Engine

An initial rule-based priority engine has been developed as the current prototype.

The system can classify referrals into priority categories such as:

* HIGH
* MEDIUM
* ROUTINE

The initial logic considers available referral information and selected priority-related factors.

6. Explainability

The initial system is designed to provide understandable reasons along with the assigned priority.

This makes the prioritisation result easier to interpret rather than presenting only a priority label.

7. Initial Application Prototype

A basic Streamlit-based application prototype has been prepared to demonstrate the project workflow.

The prototype provides the foundation for the final user-facing application.

⸻

🔄 Current Working Features

The following components are currently working as part of the Review 1 prototype:

* Dataset loading
* Initial data preprocessing
* Exploratory data analysis
* Referral information analysis
* Initial priority classification
* HIGH / MEDIUM / ROUTINE categorisation
* Priority reasoning/explanation
* Basic application prototype
* Python-based project workflow

⸻

⏳ Pending Work

The following components are planned for the upcoming stages of the project:

Machine Learning

* Feature engineering
* ML model development
* Training and testing
* Model comparison
* Performance evaluation
* Selection of an appropriate model

Advanced Prioritisation

* Improve priority scoring
* Incorporate additional relevant features
* Improve prioritisation accuracy
* Handle different referral scenarios

Explainability

* Improve explanation generation
* Present important contributing factors clearly
* Provide more detailed decision explanations

Application Development

* Improve the Streamlit dashboard
* Add better filtering and visualisation
* Improve user interaction
* Integrate the final prioritisation model

Testing & Deployment

* Functional testing
* Model testing
* Application testing
* Final integration
* Documentation
* Deployment

⸻

📊 Project Progress

Component	Status
Problem Identification	✅ Completed
Objectives Definition	✅ Completed
Dataset Preparation	✅ Completed
Data Preprocessing	✅ Completed
Initial EDA	✅ Completed
Initial Priority Logic	✅ Completed
Explainability Prototype	✅ Completed
Initial Streamlit Prototype	🟡 In Progress
Feature Engineering	⏳ Pending
Machine Learning Model	⏳ Pending
Model Evaluation	⏳ Pending
Advanced Explainability	⏳ Pending
Final Dashboard	⏳ Pending
Testing	⏳ Pending
Deployment	⏳ Pending

Overall Review 1 Progress: ~35%

⸻

🚀 Next Steps

The next development phase will focus on:

1. Performing additional feature engineering.
2. Exploring suitable machine learning approaches.
3. Training and comparing ML models.
4. Evaluating model performance.
5. Improving the priority classification mechanism.
6. Enhancing explainability.
7. Integrating the improved model into the Streamlit application.
8. Testing the complete workflow.
9. Preparing the final version for deployment.

⸻

📓 Jupyter Notebook

The notebooks/ folder contains the Jupyter Notebook developed for the Review 1 – 35% implementation.

The notebook documents the current analysis and development process, including data preparation, exploratory analysis and the initial prioritisation approach.

⸻

▶️ How to Run the Project

1. Clone the repository

git clone https://github.com/YOUR_USERNAME/radiology-referral-priority-system.git

2. Open the project directory

cd radiology-referral-priority-system

3. Install the required packages

pip install -r requirements.txt

4. Run the Streamlit application

streamlit run src/app.py

⸻

📌 Review 1 Declaration

This repository represents the first project review and approximately 35% completion stage.

The implemented components are intentionally limited to the current development stage. Machine learning, advanced prioritisation, complete evaluation, extensive testing and final deployment are planned for subsequent stages.

⸻

👩‍💻 Project Status

Current Stage: Review 1
Completion: Approximately 35%
Project Type: Software Project
Development Status: Prototype / In Progress
