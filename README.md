
# IMDb Sentiment Analysis using RNN

## Overview

This project implements a Recurrent Neural Network (RNN) using PyTorch to perform sentiment analysis on IMDb movie reviews.

The model learns from textual movie reviews and classifies them into two sentiment categories: Positive and Negative.

## Dataset

The project uses the IMDb Movie Reviews dataset.

- 50,000 movie reviews
- 25,000 training reviews
- 25,000 testing reviews
- Binary sentiment classification (Positive / Negative)

The dataset is used locally and is not included in this repository.

## Technologies Used

- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- NLP
- Jupyter Notebook

## Concepts Covered

- Text preprocessing
- Tokenization
- Vocabulary creation
- Word-to-index conversion
- Sequence processing
- Recurrent Neural Networks (RNN)
- Embedding layers
- Model training and evaluation
- Sentiment classification

## Implementation

The notebook covers:

1. Importing required libraries
2. Loading the IMDb dataset
3. Text preprocessing
4. Converting text into numerical representations
5. Preparing input sequences
6. Building the RNN model
7. Training the model using backpropagation
8. Evaluating model performance

## Project Structure

```text
dl-5/
│
├── RNN_for_sentimentanalysis.ipynb
├── README.md
└── .gitignore
```

## How to Run

1. Clone the repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Install dependencies:

   ```bash
   pip install torch numpy pandas matplotlib jupyter
   ```

3. Download the IMDb dataset separately and place it in the expected local path used by the notebook.

4. Open the notebook:

   ```bash
   jupyter notebook RNN_for_sentimentanalysis.ipynb
   ```

5. Run the notebook cells sequentially.

## Learning Outcomes

- Understanding NLP preprocessing techniques.
- Converting textual data into numerical representations.
- Understanding RNN architecture and sequential data processing.
- Implementing deep learning models using PyTorch.
- Performing binary sentiment classification.

---

**Author:** Dia Khurmi

**Domain:** Deep Learning | Natural Language Processing

**Framework:** PyTorch
