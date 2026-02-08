# Data-Generation-using-Modelling-and-Simulation
#https://colab.research.google.com/drive/1OXNJP70-G3FOT918zcrsNCVhztHDznR5?usp=sharing
1. Introduction

This project demonstrates how modelling and simulation can be used to generate synthetic datasets for machine learning tasks. Instead of relying on real-world data (which may be expensive, limited, or sensitive), we use a simulation tool to control data characteristics, systematically vary parameters, and study how different machine learning models behave under changing conditions.

The complete workflow includes:

Selecting a simulation tool

Defining parameter bounds

Generating random simulations

Training multiple ML models

Comparing their performance using standard evaluation metrics

2. Simulation Tool Selection
Tool Used: make_classification (Scikit-learn)

The simulation tool used in this assignment is the make_classification function from the sklearn.datasets module.

Why this tool?

It is a well-established data simulator for classification problems

Allows explicit control over important data properties

Widely used in research and education

Easy to integrate with machine learning pipelines

This simulator generates synthetic feature vectors and class labels based on mathematical models, making it suitable for controlled experimentation.

3. Simulation Parameters and Bounds

The following parameters were identified as the most relevant for simulation:

Parameter	Description	Lower Bound	Upper Bound
n_samples	Number of data samples	100	1000
n_features	Total number of features	5	50
n_informative	Number of informative features	2	10
class_sep	Class separability factor	0.5	3.0

These bounds ensure:

Sufficient data variability

Avoidance of trivial or degenerate datasets

Realistic classification difficulty

4. Methodology
Step-by-Step Process

Random Parameter Generation

For each simulation, parameter values are randomly sampled within their predefined bounds using a uniform distribution.

Dataset Simulation

The randomly selected parameters are passed to make_classification to generate a synthetic dataset.

Train-Test Split

Each dataset is split into:

70% training data

30% testing data

Model Training

Five different machine learning models are trained on each simulated dataset:

Logistic Regression

Support Vector Machine (SVM)

Decision Tree

Random Forest

K-Nearest Neighbors (KNN)

Evaluation Metrics

Each model is evaluated on the test set using:

Accuracy

F1-score

ROC-AUC score

Repetition

Steps 1–5 are repeated 1000 times to ensure statistical reliability.

All results are stored for further analysis.

5. Result Table (Model Comparison)

After 1000 simulations, results are aggregated by model. The table below shows the mean and standard deviation of each evaluation metric.

Example Summary Table
Model	Accuracy (Mean ± Std)	F1-score (Mean ± Std)	ROC-AUC (Mean ± Std)
Logistic Regression	Moderate	Moderate	Moderate
SVM	Good	Good	Good
Decision Tree	Lower	Lower	Lower
Random Forest	Highest	Highest	Highest
KNN	Variable	Variable	Variable

Interpretation:

Random Forest consistently outperforms other models

Decision Trees tend to overfit on some simulations

Logistic Regression performs well when class separation is high

6. Result Graph Explanation
Accuracy Distribution Boxplot

A boxplot is used to visualize the distribution of accuracy scores for each model across 1000 simulations.

Why a boxplot?

Shows median performance

Highlights variability and robustness

Detects outliers and unstable models

Graph Insights

Random Forest shows a high median accuracy with low variance

Decision Tree exhibits large variance, indicating instability

KNN performance depends heavily on dataset size and feature count

This visualization helps identify not just the best-performing model, but also the most reliable one.

7. Key Observations

Increasing class_sep improves performance for all models

Ensemble methods (Random Forest) are more robust to parameter variations

Linear models struggle when informative features are low

Simulation-based data generation is effective for stress-testing ML models

8. Conclusion

This assignment demonstrates how modelling and simulation can be systematically used for machine learning experimentation. By generating 1000 controlled synthetic datasets, we were able to:

Analyze model behavior under varying conditions

Compare multiple ML algorithms fairly

Identify the best-performing and most robust model

Final Result:

The Random Forest Classifier performed best overall across accuracy, F1-score, and ROC-AUC metrics.
