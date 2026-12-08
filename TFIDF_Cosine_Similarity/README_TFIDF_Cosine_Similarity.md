# TF-IDF and Cosine Similarity

The main objective of this experiment is to **find the most relevant document for a user's search query** using TF-IDF and cosine similarity.

In this program, we create sample documents about programming and artificial intelligence. The user enters a search query, and the program compares it with the documents.

The program uses the following Python libraries:

1. **`TfidfVectorizer`** → Converts the documents and search query into numerical vectors based on the importance of words.
2. **`cosine_similarity`** → Compares the query vector with each document vector and gives a similarity score.

Install the packages using:

**`pip install numpy scikit-learn sentence-transformers rank-bm25 faiss-cpu`**

### In the program:

1. Creates a list of sample documents.
2. Accepts a search query from the user.
3. Converts the documents into TF-IDF vectors.
4. Converts the user's query into a TF-IDF vector.
5. Calculates cosine similarity between the query and each document.
6. Displays the similarity score for every document.
7. Finds and displays the document with the highest similarity score.

This experiment helps us understand how a simple text search system can find relevant information by comparing a query with stored documents.

### How to run:

Open **`TFIDF_Cosine_Similarity.ipynb`** in Jupyter Notebook and run the cells from top to bottom. Enter a search query when prompted.
