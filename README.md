# NLP Search Engine: TF-IDF Implementation

This project is a Python-based information retrieval system that uses the **TF-IDF** (Term Frequency-Inverse Document Frequency) algorithm to rank and find the most relevant documents based on a user query.

## Key Features
- **Text Preprocessing**: Includes Tokenization, Stopwords removal, and Stemming using the `NLTK` library.
- **TF-IDF Calculation**: Custom implementation of the TF-IDF matrix for a given corpus.
- **Matching Score**: A ranking system that calculates the similarity between a query and documents.

## Tech Stack
- **Language**: Python
- **Libraries**: `NLTK`, `NumPy`, `Pandas`
- **Environment**: Jupyter Notebook / Google Colab

## How it works
The system takes a collection of text documents, processes them to extract meaningful words, and creates a mathematical representation (TF-IDF). When a user enters a query like `wolf HORSE`, the system identifies the most relevant documents by calculating a matching score.
