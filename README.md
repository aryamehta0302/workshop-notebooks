# Machine Learning to Deep Learning: A Complete Curriculum

Welcome to the **Machine Learning to Deep Learning Comprehensive Curriculum**. This repository contains a progressive set of 8 educational Jupyter Notebooks designed to take a learner from zero Machine Learning knowledge to a firm conceptual grasp of advanced Deep Learning pipelines.

## What This Curriculum Contains
This curriculum is purely educational. It focuses on:
* **Conceptual Clarity:** Breaking down complex mathematics into intuitive, beginner-friendly explanations.
* **Progressive Learning:** Each notebook builds directly on the vocabulary and concepts established in the previous one.
* **Why it Matters:** We don't just teach *how* an algorithm works, but *why* it was invented and *when* to use it.
* **Common Pitfalls:** Highlighting the mistakes beginners make (like Data Leakage) before they happen.

## Who is this for?
This curriculum is designed for:
* **Interns and Junior Developers** transitioning into AI/ML roles.
* **Students** looking for a structured, unified mental model of the AI landscape.
* **Software Engineers** who understand traditional programming but need to grasp the "learning" paradigm.

## Recommended Learning Order
The notebooks are strictly sequential. They must be read in the following order:

1. `01_ML_Foundations.ipynb`
2. `02_Data_Preprocessing_and_Feature_Engineering.ipynb`
3. `03_Supervised_Learning.ipynb`
4. `04_Unsupervised_Learning.ipynb`
5. `05_Model_Evaluation_and_Optimization.ipynb`
6. `06_Deep_Learning_Foundations.ipynb`
7. `07_Advanced_Deep_Learning_and_End_to_End_Pipeline.ipynb`
8. `08_Types_of_Models.ipynb`

## Prerequisites
* Basic understanding of programming concepts (variables, loops, functions).
* Familiarity with simple data structures (tables, rows, columns).
* *No prior Machine Learning knowledge is required.*

## Required Python Libraries
While these notebooks are designed to be read conceptually (they do not require execution to understand the material), the code snippets utilize the standard AI/ML stack:
* `python 3.8+`
* `numpy`
* `pandas`
* `matplotlib`
* `scikit-learn`
* `tensorflow` (or equivalent PyTorch syntax conceptually)

## How to Open the Notebooks
You can open these `.ipynb` files using any standard Jupyter environment:
1.  **Locally:** Install Jupyter (`pip install jupyterlab`) and run `jupyter lab` in this directory.
2.  **VS Code:** Open the folder in Visual Studio Code and install the Jupyter extension.
3.  **Google Colab:** Upload the notebooks directly to Google Colab for a cloud-based reading experience.

---

## What Each Notebook Teaches

### Notebook 1: Machine Learning Foundations
Establishes the core vocabulary (Features, Labels, Training, Inference). Explains the difference between AI, ML, and DL, and introduces the major paradigms (Supervised, Unsupervised, Reinforcement Learning).

### Notebook 2: Data Preprocessing and Feature Engineering
Teaches the "Garbage In -> Garbage Out" principle. Covers handling missing values, encoding categorical data, scaling numbers, engineering features, and the critical danger of Data Leakage (and how Pipelines solve it).

### Notebook 3: Supervised Learning
Dives into the mechanics of algorithms that learn from labeled data. Covers Regression (Lines of best fit) and Classification (Logistic, KNN, Decision Trees, Random Forests, SVMs, Naive Bayes).

### Notebook 4: Unsupervised Learning
Explores how algorithms find hidden structures without labels. Covers Clustering (K-Means, Hierarchical, DBSCAN), Dimensionality Reduction (PCA), and Anomaly Detection (Isolation Forests).

### Notebook 5: Model Evaluation and Optimization
Teaches how to mathematically prove a model is useful. Covers Classification vs. Regression metrics, the Bias-Variance Tradeoff, Cross-Validation, and Hyperparameter Tuning (Grid Search).

### Notebook 6: Deep Learning Foundations
Transitions from traditional ML to Neural Networks. Explains Artificial Neurons, Activation Functions, Loss Functions, Forward Propagation, Backpropagation, and Optimizers (Adam).

### Notebook 7: Advanced Deep Learning and End-to-End Pipeline
Introduces specialized architectures for images (CNNs) and sequences (RNNs, LSTMs, Transformers). Covers Transfer Learning and advanced training tricks (Dropout, Batch Norm). Concludes with a grand unified mental model of the entire ML -> DL ecosystem.

### Notebook 8: Types of Models in ML and DL
A comprehensive cheat sheet covering the major families of models (Linear, Tree-based, Instance-based, SVMs, MLPs, CNNs, RNNs, Transformers, and Generative models). Explains exactly when and why to use each model based on the type and size of the dataset.

---

## Suggested Teaching Sequence for Instructors / Intern Mentors

If you are using this curriculum to onboard an intern or mentor a junior developer, follow this cadence:

*   **Week 1 (Foundations & Data):** Have the mentee read Notebooks 1 and 2. Discuss Data Leakage extensively, as it is the most common industry error.
*   **Week 2 (Traditional ML):** Have the mentee read Notebooks 3, 4, and 5. Assign a small practical project using `scikit-learn` (e.g., predicting Titanic survivors or house prices) requiring a Train/Test split and Cross-Validation.
*   **Week 3 (Deep Learning Basics):** Have the mentee read Notebook 6. Ensure they can verbally explain the difference between an Epoch, a Batch, and an Iteration, and conceptually explain Backpropagation without complex math.
*   **Week 4 (Advanced AI & Pipelines):** Have the mentee read Notebook 7. Discuss how Foundation Models (Transformers) fit into the wider ecosystem, and how Transfer Learning saves millions of dollars in compute.


---

*Created by Arya Mehta*
