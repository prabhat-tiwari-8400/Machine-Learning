# Machine Learning 
We try to learn our computer to understood pattern, takes decision.

# Types of Machine Leaning
1. Supervised Machine Learning
2. Unsupervised Machine Learning 
3. Reinforcement Learning

# Supervised Machine Learning
There are two types of algorithm used in Supervised Machine Learning
1. Classification :
It is used to define class or Catogery
Example :- detecting spam or not spam
Catogeries cats,doga,r  bbits....etc
Used for Grade prediction
Used to define Benign or Malignant Tumours

2. Regression:-
It is used when the prediction output is contineous numerical value.
Example :- Predictiction of AQI, Stock price Prediction...etc.

# Algorithms :-
Method which are used for Train the model and output prediction
1. Linear Regression   -> Regression Problem
2. Logistic Regression  -> Classification Problem
3. KNN  -> For both Regression and Classification Problem
4. Decision Tree  -> Regression and Classification
5. Naive Baye's  -> Classification
6. SVM  -> FOr both regresson and classification

# Scikit Learn :-
Open source ML library that supports supervised and unsupervised learning
Well known document easy to learn
Work with numpy(np) and pandas (pd)

# Supervised Learing - Model Prepration :
1. Data Preprocessing 
2. Feature Engineering
3. Train / Test Model
4. Fix overfit and Underfit

# Residual Error :
(Actual VAlue  -  BFT Line values)

y = mx+c  where m is slope and c is intercept
h(theeta) = (theeta)0 + (theeta)1*X1    where h(theeta) is hypothesis function  and (theeta)0 is Bias/intercept and (theeta)1 * X1 is 1st feature and also known as hypothesis equation.

# Cost Function :-
Measure How well the model's prediction match the actual data.
It measure the difference between actual values and predicted values

for m data points :- \[
J(w,b)=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2
\]

1. Mean Square Error (MSE) :-
\[
J(w,b)=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2
\]

for linear regression cost function =   \[
J(w,b)=\frac{1}{2n}\sum_{i=1}^{n}(y_i-\hat y_i)^2
\]

@ Lower cost means better prediction on training data

# Gradient Minima :-
Global Minima is a point where the cost function reaches its lowest possible value over the entire allowed parameter space.
Model tries to find the minimum values range of weight and bias from data to minimize cost function , when weight or bias is minimum then cost function is minimum and then cost function also become minimum then the residual error chances also minimum.

for Linear Regression :- y = wx + b 

# How does the model reach global minima?
It uses an optimization algorithm called Gradient Descent.

The basic process:
1. Initialize weight and bias with some values.
2. Calculate predictions.
3. Calculate cost.
4. Calculate gradients (direction of change).
5. Update weight and bias.
6. Repeat until the cost stops decreasing significantly.

# Important difference:
- Global minimum: The absolute lowest cost.
- Local minimum: Lowest cost in a nearby region, but another region may have a lower cost.

# . Penalty in Linear Regression
Now imagine you have a model with many input features:
- Age
- BMI
- Children
- smoker
- Region
- Charges
Sometimes the model assigns very large weights to features to fit the training data extremely closely.

This can lead to overfitting.

@ Overfitting means:

Learning data instead of learning pattern is known as overfitting.
The model performs very well on training data but poorly on new, unseen data.
Data can be passed theough outliers.
Model is complex

@ Underfitting :-
Very simple models means not able to represent the data properly
It has high bias and low varience
Accuracy from training data can be high but not in Testing
Sensitive for very small changes in data
Training and testing wrong prediction after changingthe data also

# What is a penalty?
A penalty is an additional term added to the cost function to discourage large weights.

In simple words:

We tell our model:

"Don't just minimize prediction error. Also avoid unnecessarily large weights."

This is called Regularization.

# Overfitting Fixes :-
1. Reducing Parameters
2. Reducing Neuron Layers
3. Adding Regularization Techniques
4. Decreasing number of Features

# Underfitting Fixes :-
1. Increase Model complexity
2. Increasing Parameter
3. Increasing Neurons Layers
4. Reducing Regularization
5. Increasing number of Features

# Analyzing Dataset :
1. If r2 score (MSE) for training is Low and testing is also know then   -> Underfit
2. if r2 score (MSE) for training data is too high but testing is low    -> Overfit

@ For Consideration :- Training Data MSE is slightly greater than Testing Data.

# Regularization :-
It is a technique that usually helps generalization.
It is used when we have Overfitting Conditions.
In regularization COst should not be zero

We add Penalty , so cost function should not be zero.
1. Lasso Regression    -> also known as L1 Regularization
2. Ridge Regression    -> Also known as L2 Regularizaion
3. Elastic Net         -> (Combination of L1 and L2)


