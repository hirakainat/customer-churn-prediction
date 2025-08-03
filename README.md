# customer-churn-prediction
here is the colab link for the customer churn predictions
https://colab.research.google.com/drive/1XM10dJIKc6741sDAgiFxW8cj8I9TYfmc
Customer Churn Prediction using Deep Learning | Keras
Learning Project – Binary Classification with Neural Networks

As part of my deep learning journey, I worked on a customer churn prediction project using the Keras library. The goal was to predict whether a credit card customer will leave (churn) based on their profile and usage behavior.

📊 Dataset
Real-world Credit Card Customer Dataset

Includes features like Credit Limit, Tenure, Balance, Transactions, Gender, Income Category, etc.

🔧 Data Preprocessing
✅ Handled categorical variables (label encoding / one-hot encoding)

✅ Scaled features using standardization

✅ Split data into training and testing sets

🧠 Model Architecture (Neural Network)
Built using Keras Sequential API

🔹 Input Layer → processed features

🔹 Hidden Layers:

1st Dense Layer: with ReLU activation

2nd Dense Layer: with Sigmoid activation

🔹 Output Layer: single neuron with Sigmoid activation for binary classification

⚙️ Model Compilation
Loss Function: Binary Crossentropy

Optimizer: Adam

Metrics: Accuracy

✅ Results
Achieved 83.95% test accuracy

Evaluated the model using:

Accuracy score

Training vs validation loss plots

Precision, recall, F1 score (optional extension)

📚 What I Learned
How to apply deep learning to binary classification problems

Importance of data preprocessing before training models

How to evaluate a model using real-world metrics

Hands-on experience with Keras, activation functions, and optimization techniques

🛠️ Tools & Technologies
Python

Pandas, NumPy

Keras (with TensorFlow backend)

Scikit-learn

Matplotlib / Seaborn (for visualization)
