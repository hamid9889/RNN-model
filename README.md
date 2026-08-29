# RNN Sentiment Analysis

This project is a simple Sentiment Analysis model using **RNN (Recurrent Neural Network)** and **TF-IDF**.

The model is trained on movie reviews and predicts whether a review is **Positive** or **Negative**.

## Project Overview

In this project, movie reviews are processed and converted into numerical features using TF-IDF.

Then, these features are given to an RNN model for sentiment classification.

The model achieved around **85% accuracy** on the test data.

## Technologies Used

- Python
- PyTorch
- NLTK
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook

## How It Works

The project follows these steps:

1. Load the movie review dataset
2. Clean the review text
3. Convert text into lowercase
4. Remove URLs and HTML
5. Remove punctuation
6. Remove stopwords
7. Apply stemming
8. Convert text into TF-IDF features
9. Train the RNN model
10. Test the model
11. Predict Positive or Negative sentiment

## Model

The project uses a PyTorch RNN model.

The TF-IDF vectorizer is configured with a maximum of **5000 features**.

During training, the model processes the input features and learns to classify the reviews into two classes:

- Positive
- Negative

## Accuracy

The model achieved approximately:

**85.15% Test Accuracy**

## Prediction

After training, a new movie review can be given to the model for prediction.

Example:
predict_sentiment("This movie was amazing and I really loved it")
output:
Sentiment: Positive
Probability: 0.91
