# Toxic Text Classification

This repository contains a project for detecting and classifying toxic comments. It features a custom-built machine learning model and a modern web interface to interact with the classification system.

## Project Structure

The project is divided into two main parts:

- **`Toxic_comments_classification/`**: Contains the machine learning pipeline. It uses Python, TensorFlow/Keras, and Gensim's Word2Vec to train an LSTM-based deep learning model capable of classifying text into multiple categories of toxicity (e.g., `toxic`, `severe_toxic`, `obscene`, `threat`, `insult`, `identity_hate`).
- **`toxisense/`**: A React frontend built with Vite and styled with Tailwind CSS. It provides a modern, user-friendly interface for inputting text and viewing the classification results.

## Technologies Used

- **Machine Learning**: Python, TensorFlow, Keras, Pandas, NLTK, Gensim (Word2Vec)
- **Frontend**: React, Vite, TypeScript, Tailwind CSS, Axios, React Router

## Contributors

- [@balu061128](https://github.com/balu061128)
