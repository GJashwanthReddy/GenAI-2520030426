# Sentence Embeddings Generation

The main objective of this experiment is to **convert sentences into numerical embeddings using a pre-trained Sentence Transformer model**.

In this program, we use the **`all-MiniLM-L6-v2`** model to generate an embedding for each sample sentence. These embeddings represent the sentences as numerical values that can be used in tasks such as semantic search and sentence similarity.

The program uses the following Python library:

1. **`SentenceTransformer`** → Loads the pre-trained embedding model and converts the sentences into embeddings.

Install the packages using:

**`pip install numpy scikit-learn sentence-transformers rank-bm25 faiss-cpu`**

### In the program:

1. Loads the pre-trained `all-MiniLM-L6-v2` model.
2. Creates a list of sample sentences.
3. Generates embeddings for all the sentences using the model.
4. Displays the number of sentences and the embedding dimensions.
5. Prints the embedding values for each sentence.
6. Displays the first five values of each embedding.

This experiment helps us understand how text can be represented as numerical embeddings. These embeddings can help AI applications compare the meaning of sentences, even when they use different words.

### How to run:

Open **`Sentence_Embeddings_Generation.ipynb`** in Jupyter Notebook and run the cells from top to bottom. The first run may take some time because the pre-trained model needs to be downloaded.
