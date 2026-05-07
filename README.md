# Iris_supportvectormachine
Iris Flower Classification using Support Vector Machine (SVM)

This project demonstrates how to use the Iris dataset to build a Support Vector Machine (SVM) classification model using Python and Scikit-learn. The model predicts the species of iris flowers based on sepal and petal measurements.

📌 Project Overview

The Iris dataset is one of the most popular datasets in Machine Learning for classification problems.
In this project:

The Iris dataset is loaded using Scikit-learn
Data preprocessing and visualization are performed
SVM Classifier is trained on the dataset
Predictions and accuracy evaluation are done
Decision boundaries are visualized

The dataset contains three flower classes:

Iris Setosa
Iris Versicolor
Iris Virginica

These classes are represented as:

0 → Setosa
1 → Versicolor
2 → Virginica
🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Scikit-learn
Google Colab
📂 Dataset Information

The dataset contains 150 flower samples with the following features:

Sepal Length
Sepal Width
Petal Length
Petal Width

Target column:

0 → Setosa
1 → Versicolor
2 → Virginica
🚀 Steps Performed
Import libraries
Load Iris dataset
Create DataFrame
Data visualization
Train-test split
Train SVM model
Predict outputs
Evaluate accuracy
Plot decision boundary
📈 Machine Learning Algorithm
Support Vector Machine (SVM)

SVM is a supervised machine learning algorithm mainly used for classification problems.

It works by finding the best boundary (hyperplane) that separates different classes of data points.

Advantages of SVM:

Effective for classification
Works well with high-dimensional data
Good accuracy
Handles linear and non-linear data
📊 Output

The model classifies iris flowers based on flower measurements and predicts the correct species.

Example:

Input:
Petal Length = 5.1
Petal Width = 1.8

Predicted Output:
Virginica
📷 Visualization

The project also visualizes:

Scatter plots
Decision boundaries
Support vectors

to better understand how SVM separates different flower classes.

🎯 Learning Outcomes

By completing this project, you will understand:

Supervised Learning
Classification
SVM Algorithm
Feature Selection
Model Evaluation
Data Visualization
▶️ Run the Project

Clone the repository:

git clone <your-github-repository-link>

Install required libraries:

pip install pandas numpy matplotlib scikit-learn

Run the notebook in Jupyter Notebook or Google Colab.

📌 Conclusion

This project provides a beginner-friendly implementation of the Support Vector Machine algorithm using the Iris dataset. It helps in understanding classification concepts, decision boundaries, and how machine learning models predict categorical outputs.
