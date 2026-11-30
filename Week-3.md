# Week 3 - Machine Learning Essentials
 
This week moves from data preparation into actual model building - supervised learning, classification vs regression, evaluation metrics, and train-test/cross-validation practices. Each day's activities and learning outcomes are documented below.
 
---
 
# Day 11 - Introduction to Supervised Learning: Classification & Regression
 
**Date:** 14/07/2026 <br>
**Week:** 3 · Foundational Course <br>
**Session Focus:** Supervised Learning Fundamentals
 
---

### Session Summary
Today’s session marked the transition from data preparation to active model building by introducing **Supervised Learning**. The core concept involves training an algorithm on a labeled dataset, where both the input features and the corresponding target outputs (labels) are provided. By analyzing these pairs, the model learns the underlying mapping function, allowing it to predict outcomes for new, previously unseen data—much like a student learning to solve problems by studying examples and their solutions.

**Trainer's Notes (Colab):** [Day 11 Notes](https://colab.research.google.com/drive/1kUVNb4Gl54pCHssdhx73EnAEZBmQL5Fw?usp=sharing)

---

### Topics Covered

### The Supervised Learning Workflow
Every project follows a consistent, cyclical pipeline:
1.  **Data Collection & Preparation**: Utilizing the cleaning and feature engineering techniques from previous sessions.
2.  **Splitting**: Dividing the data into training and testing sets to evaluate performance objectively.
3.  **Model Training**: Allowing the algorithm to learn patterns from the training data.
4.  **Evaluation**: Testing the model's accuracy on the unseen test set.
5.  **Prediction**: Using the trained model to forecast outcomes for new inputs.

### Classification vs. Regression
Choosing the correct approach depends entirely on the nature of the target variable:

*   **Classification**: Used when the goal is to assign observations to discrete, predefined categories (e.g., "Placed" vs. "Not Placed" or "Spam" vs. "Not Spam"). These models often calculate probabilities for each class and apply a threshold to finalize the category.
*   **Regression**: Used when the target is a continuous numerical value. Instead of labels, the output is a real number (e.g., salary predictions, house prices, or temperature).

### Core Algorithms
*   **Classification**: Logistic Regression, Naive Bayes, K-Nearest Neighbors (KNN), Support Vector Machine (SVM), Decision Tree, and Random Forest.
*   **Regression**: Linear Regression, Ridge Regression, and Lasso Regression.

---

### Practical Application & Generalization
The session demonstrated the versatility of **Logistic Regression** by applying the exact same workflow to two distinct domains:
*   **Student Placement**: Predicting placement status based on features like CGPA, attendance, and study hours.
*   **Teen Mental Health**: Predicting depression labels using factors such as social media usage, sleep, and stress levels.

The success of these models—reaching ~80.6% and ~99% accuracy respectively—underscored that supervised learning is not domain-specific. Rather, it is a robust, generalizable framework where the model weighs the *combination* of all input features to arrive at a prediction, rather than relying on any single variable in isolation.

---

### Key Learnings
*   **Target-Driven Choice**: The format of the output variable dictates the selection between classification and regression models.
*   **Feature Synergy**: Models derive their predictive power from the interaction of multiple features, reflecting complex real-world relationships.
*   **Consistency**: The same pipeline—train/test split, algorithm application, and prediction—remains effective even when shifting from academic datasets to sensitive, real-world health applications.

---

### Summary
Supervised learning transforms raw, labeled data into predictive capability. By mastering the fundamental workflow—from data split to final evaluation—one can apply these models across diverse fields, moving from simple descriptive analysis to proactive, data-driven decision making.

---

# Day 12 - Comparing Classification Algorithms: Naive Bayes, KNN & SVM
 
**Date:** 15/07/2026 <br>
**Week:** 3 · Foundational Course <br>
**Session Focus:** Classification Algorithm Comparison
 
---
 
### Session Summary
Building on Day 11's Logistic Regression model, the session introduced three more classification algorithms - Naive Bayes, K-Nearest Neighbors (KNN), and Support Vector Machine (SVM) - and trained all three on the same Teen Mental Health dataset (predicting Depressed/Not Depressed from social media hours, sleep hours, academic performance, stress, anxiety, and addiction level), so their accuracy and behavior could be directly compared side by side.
 
**Trainer's Notes (Colab):** [Day 12 Notes](https://colab.research.google.com/drive/18R61tX4X_RBEh79kUJpXe_TUqo72gMbc?usp=sharing)
 
---
 
### Topics Covered
 
- **Naive Bayes**
A probabilistic algorithm based on Bayes' Theorem - predicts the class with the highest probability given the input features. Very fast, works well on small datasets, and excellent for text classification (like spam detection), but assumes features are independent, which hurts accuracy when features are correlated. On the Teen Mental Health dataset, it reached about 99.2% accuracy.
 
- **K-Nearest Neighbors (KNN)**
Predicts the class of a new point by majority vote among its K nearest neighbors (e.g., with K=3, if 2 of 3 nearest points are Class A, the new point is Class A). Simple, no real training step, good for small datasets - but slow on large datasets and sensitive to feature scaling and noise. Reached about 98.3% accuracy on the same dataset, and disagreed with Naive Bayes on one test case despite similar overall accuracy.
 
- **Support Vector Machine (SVM)**
Finds the best boundary (hyperplane) that separates classes, maximizing the margin between them. Can be **Linear** (straight boundary) or **Non-Linear** (curved boundary, for classes that overlap or enclose each other). High accuracy, works well on high-dimensional data - but slow on very large datasets and needs feature scaling. Reached about 98.3% accuracy, matching KNN.
 
- **Comparing All Three**
Naive Bayes (99.17%) edged out KNN and SVM (both 98.33%) on this dataset. A "best algorithm for the situation" guide was also shared: Naive Bayes for spam/email/medical text, KNN or SVM for student placement, Naive Bayes or SVM for medical diagnosis, SVM for image classification and face recognition, and KNN for recommendation systems.
 
---
 
## Key Learnings
- No single algorithm is universally "best" - the right choice depends on dataset size, feature correlation, and whether the problem is more probability-based, distance-based, or boundary-based.
- Similar overall accuracy doesn't mean two models agree on individual predictions, as seen when Naive Bayes and KNN/SVM disagreed on the same test case.
- Real-world algorithm choice (spam detection, face recognition, recommendations) often follows well-known patterns worth remembering, rather than needing to test everything from scratch each time.
---
 
## Reflection
Comparing three algorithms on the exact same dataset and test case made the differences between them click much faster than reading about them separately would have. It was surprising that Naive Bayes and KNN/SVM disagreed on one prediction despite all having 98%+ accuracy - a good reminder that accuracy alone doesn't tell the whole story. The "best algorithm for the situation" table feels like something worth keeping handy for the minor project.
 
---

# Day 13 - Minor Project Progress Review

**Date:** 16/07/2026 <br>
**Week:** 3 · Foundational Course <br>
**Session Focus:** Project Status Check-in with Mentor

---

### Session Summary
Instead of a new topic, today's session was a **progress review** - the mentor went around the batch checking every student's minor project status, covering a wide range of domains (healthcare prediction, sales forecasting, bug tracking, recommendation systems, fraud/spam detection, and more), and gave feedback or next-step suggestions to each student individually.

---

### My Project: MediVitals AI Pro
MediVitals AI Pro is a health-risk analysis tool. The user enters or uploads blood-test values (manually or through a scanned lab report read with OCR), and a model trained on the NHANES dataset estimates an overall health-risk score. The result is shown on a web dashboard with an AI-generated explanation of the findings.

**Mentor's Questions & My Answers:**
- **Progress so far:** Presented the project idea and the NHANES dataset to the mentor, and explained the problem I am solving: estimating health risk from routine blood-test values.
- **What's pending:** Preparing the data, training and comparing the models, and building the web dashboard around the final model.
- **Why Random Forest (with Logistic Regression as baseline):** The task is a binary classification problem on tabular data (alive vs deceased outcome in NHANES). Logistic Regression is an interpretable baseline, while Random Forest handles non-linear relationships between biomarkers and gives feature importance, which fits the Day 11, 12 and 14 sessions on choosing and comparing classification algorithms.

---

### Next Steps
- Clean and merge the NHANES data and train the baseline and Random Forest models.
- Evaluate the models and select the final one.
- Build the web interface so the prediction can be used outside a notebook.

---

### Key Learnings
- Choosing the algorithm should follow from the problem type (binary classification on tabular data), not from habit.
- Explaining my project to the mentor made me clarify its scope and what remains to be done.

---

### Reflection
The review made it clear how much of the project is still ahead, and that I should apply the techniques from this week, such as classification algorithms and feature importance, directly to my own data.

---

# Day 14 - Decision Tree & Random Forest
 
**Date:** 17/07/2026 <br>
**Week:** 3 · Foundational Course <br>
**Session Focus:** Tree-Based Classification Algorithms
 
---
 
### Session Summary
The session covered two tree-based algorithms - Decision Tree and Random Forest - continuing the classification comparison from Days 12 and 13 on the same Teen Mental Health dataset (predicting Depressed/Not Depressed).
 
**Trainer's Notes (Colab):** [Day 14 Notes](https://colab.research.google.com/drive/1YaDdfkLf5ygS8nP3pG1b1lyx8AQv_3lA?usp=sharing)
 
---
 
### Topics Covered
 
**Decision Tree**
- Splits a dataset using "if-then-else" logic, forming an upside-down tree of yes/no questions (e.g., "Is stress_level <= 6.5?" then "Is sleep_hours <= 5.85?").
- Uses **Gini Impurity** or **Entropy** to measure how mixed a node is, and **Information Gain** to pick the best feature to split on at each step.
- Advantages: easy to visualize and interpret.
- Disadvantages: prone to overfitting.
- Result: reached a perfect 1.00 accuracy on the dataset - first split was on stress_level, then sleep_hours and anxiety_level for harder cases.
- Note: a 100% score is unusually high and likely reflects overfitting on a small minority class rather than genuinely perfect prediction.
  
**Random Forest**
- Builds an ensemble of many Decision Trees, each trained on a different data subset, then combines predictions through voting ("wisdom of the crowd").
- Advantages: more accurate and resistant to overfitting than a single tree.
- Disadvantages: slower, uses more memory, harder to interpret.
- Result: reached about 97.9% accuracy - slightly lower than the single tree, but likely more trustworthy since it doesn't overfit as easily.
- Feature importance ranking: sleep_hours mattered most, followed by daily_social_media_hours, anxiety_level, and stress_level; academic_performance and addiction_level mattered least.
---
 
## Key Learnings
- A perfect 100% accuracy (like the single Decision Tree here) is often a red flag for overfitting, not a sign of a great model.
- Random Forest trades a bit of raw accuracy for more stability by combining many trees instead of relying on one.
- Feature importance from Random Forest is useful beyond just prediction - it shows which inputs actually drive the outcome (sleep and social media use mattered most for depression here).
---
 
## Reflection
Seeing the Decision Tree hit 100% accuracy was a good practical lesson in not trusting a perfect score blindly - Random Forest's slightly lower but more balanced accuracy felt more believable. The feature importance chart was the most useful output today, since it directly shows which factors the model is actually relying on. Want to check feature importance on my own dataset once the model is retrained.
 
---

# Day 15 - Linear Regression, Ridge & Lasso

**Date:** 20/07/2026 <br>
**Week:** 3 · Foundational Course <br>
**Session Focus:** Regression Models and Regularization Techniques

---

### Session Summary
The session shifted focus from classification to regression models, exploring **Linear Regression** alongside regularized variations (**Ridge** and **Lasso Regression**) using the same Teen Mental Health dataset features to predict continuous outputs and evaluating performance.

**Trainer's Notes (Colab):** [Day 15 Notes](https://colab.research.google.com/drive/1CEDhIxBYtFLH8BZIYJ0hx2MWCNhlI-JV?usp=sharing)

---

### Topics Covered

**Linear Regression**
- A supervised learning algorithm used to predict continuous numerical values by finding the best-fit straight line between input features and the target variable.
- Uses all features without penalizing coefficients, which can lead to overfitting if many irrelevant features exist.
- Results: Achieved an accuracy of 0.975 (via thresholding continuous predictions at 0.5), an R2 Score of ~0.1277, and a Mean Squared Error (MSE) of ~0.0212.

**Ridge Regression (L2 Regularization)**
- A regularized version of Linear Regression that adds an L2 penalty to the cost function.
- Characteristics: Keeps all features, reduces their influence by shrinking coefficients toward zero, and handles multicollinearity well.
- Results: Maintained identical performance metrics (Accuracy: 0.975, R2 Score: ~0.1277, MSE: ~0.0212) while reducing coefficient magnitudes.

**Lasso Regression (L1 Regularization)**
- Adds an L1 penalty to the cost function, shrinking some coefficients completely to zero and automatically performing feature selection.
- Characteristics: Removes unnecessary features entirely, producing simpler, more interpretable models ideal for datasets with many irrelevant variables.
- Results: Accuracy: 0.975, R2 Score: ~0.1214, MSE: ~0.0214, successfully zeroing out irrelevant features like favorite color or sports.

---

## Key Learnings
- Linear Regression uses all available features as-is, which risks sensitivity to noise and irrelevant data.
- Ridge Regression controls large coefficients using L2 penalties without dropping features, making it robust against multicollinearity.
- Lasso Regression performs automatic feature selection using L1 penalties, driving coefficients of useless features down to zero to simplify the model.

---
## Reflection
Comparing Linear, Ridge, and Lasso side-by-side in a summary dataframe clearly showed how regularization impacts coefficients without drastically destroying model accuracy. Lasso's ability to zero out irrelevant features makes it extremely practical when dealing with messy or high-dimensional real-world datasets. Want to apply Lasso to my own project data to automatically weed out noise features.

---

 

---

# Weekly Progress Report – Week 3

**Week:** 3  
**Duration:** 14/07/2026 – 20/07/2026  
**Focus Area:** Machine Learning Essentials

## 1. Weekly Objectives

- Understand the fundamentals of Machine Learning.
- Learn the difference between supervised and unsupervised learning.
- Understand regression and classification techniques.
- Explore different machine learning algorithms.
- Learn model evaluation metrics.
- Understand train-test splitting and cross-validation.
- Develop an understanding of model performance and prediction.

## 2. Work Completed

During the third week of training, the focus shifted towards understanding the fundamentals of Machine Learning and its practical applications.

The following concepts were covered:

- Studied the basic concepts and applications of Machine Learning.
- Understood supervised learning and its major categories.
- Explored regression techniques for predicting continuous values.
- Studied classification techniques for predicting categorical outcomes.
- Learned about different machine learning algorithms.
- Understood the importance of splitting datasets into training and testing sets.
- Explored cross-validation for evaluating model performance.
- Studied evaluation metrics used to measure the performance of machine learning models.

## 3. Practical Work and Resources

- Explored machine learning concepts through practical examples.
- Studied the process of preparing datasets for model training.
- Understood how training and testing datasets are used.
- Explored the application of regression and classification.
- Referred to trainer-provided learning materials and practical notebooks.

## 4. Challenges Faced

- Understanding the differences between regression and classification.
- Selecting suitable machine learning algorithms for different problems.
- Understanding the purpose of training and testing datasets.
- Interpreting different evaluation metrics.
- Understanding how cross-validation helps in evaluating model performance.

## 5. Learning Outcomes

By the end of Week 3, I developed an understanding of supervised machine learning and its applications. I learned the basic concepts of regression and classification, along with the importance of train-test splitting, cross-validation and evaluation metrics in building reliable machine learning models.

## 6. Weekly Progress Summary

| Parameter | Status |
|---|---|
| Machine Learning Fundamentals | Covered |
| Supervised Learning | Covered |
| Regression | Covered |
| Classification | Covered |
| Machine Learning Algorithms | Studied |
| Train-Test Split | Covered |
| Cross-Validation | Covered |
| Evaluation Metrics | Studied |

**Overall Progress:** Developed a foundational understanding of supervised machine learning and model evaluation techniques.

**Next Week's Focus:** Machine Learning and EDA Integration, including feature selection, hyperparameter tuning, ML pipelines and model interpretation.

---

[Back to Diary Home](README.md)

