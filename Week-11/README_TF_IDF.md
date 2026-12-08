# TF-IDF Document Vectorization

The main objective of this experiment is to **convert text documents into numerical values using TF-IDF**.

TF-IDF stands for Term Frequency-Inverse Document Frequency. It helps identify how important a word is in a document compared with the complete collection of documents.

The program uses the following Python library:

1. **`TfidfVectorizer`** → Converts the sample documents into TF-IDF vectors and creates a vocabulary of the words.

Install the packages using:

**`pip install numpy scikit-learn sentence-transformers rank-bm25 faiss-cpu`**

### In the program:

1. Creates a list of sample documents related to machine learning and artificial intelligence.
2. Creates a TF-IDF vectorizer.
3. Converts the documents into a TF-IDF matrix.
4. Displays the vocabulary created from the documents.
5. Displays the TF-IDF matrix.
6. Prints the vector representation of each document.

This experiment helps us understand how computers represent text as numbers so that the text can be used for search, comparison, and other machine learning tasks.

### How to run:

Open **`TF_IDF.ipynb`** in Jupyter Notebook and run the cells from top to bottom.
