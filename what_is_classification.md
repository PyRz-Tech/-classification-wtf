# classification
Why the answer has to be a fixed label (or several), not just any number like regression

Classification is basically a bunch of models whose whole job is to slap a “label” or “class” on new data. Just imagine it as the final layer sitting on top of a ton of complicated math that at the very end says: “So, which category does this thing belong to?”

The huge difference with Regression is this:  
- In Regression we’re predicting a continuous number (house price, temperature, height, weight…) – something you can draw as a nice smooth line or curve on a graph.  
- In Classification we’re predicting something discrete and limited – the answer can only be one of a few specific labels, not any random number.

Some of the most famous classification models:  
KNN, SVM, Decision Tree, Random Forest, Logistic Regression (yeah the name says “regression,” but it’s actually a super strong classification model that calculates the probability of belonging to each class), Naive Bayes, neural networks, and many more…

Types of Classification:  
1. Binary → only two possible answers (yes/no, spam/not spam, sick/healthy, 1/0, cat/dog)  
2. Multi-class → more than two classes, but each data point gets exactly one label (e.g. animal recognition: cat, dog, bird, rabbit… or handwritten digit recognition 0–9)  
3. Multi-label → one data point can have several labels at the same time (e.g. photo tags: dog + beach + sunset + kid)

In the end, in standard Classification, all possible labels are already known and have been seen in our training dataset. The model just learns to put new data into one of those known categories (or several in multi-label cases).

Bottom line: the output is discrete and the number of possible outcomes is limited, unlike Regression where there are basically infinite possible values.

---
[![Main Repo](https://img.shields.io/badge/Main_Repo-000000?style=flat&logo=github&logoColor=white)](README.md)
