# BERT vs GPT-2 vs FLAN-T5: Transformer Comparison

The main objective of this experiment is to **compare how different transformer models handle text-based tasks**.

In this program, we use three pre-trained models:

1. **BERT** → An encoder-only model used here to predict a missing word.
2. **GPT-2** → A decoder-only model used to generate and continue text.
3. **FLAN-T5** → An encoder-decoder model used to follow instructions such as filling blanks, continuing sentences, and summarizing text.

The program uses the following Python libraries:

1. **`torch`** → Used to run the models.
2. **`transformers`** → Used to load the models and run the tasks.

Install the required packages using:

**`python -m pip install torch transformers matplotlib seaborn`**

### In the program:

1. Loads the BERT, GPT-2, and FLAN-T5 models.
2. Performs a fill-in-the-missing-word task using all three models.
3. Tests sentence continuation using the models.
4. Performs a summarization task and compares the outputs.
5. Displays the results so we can observe how each model handles the tasks.

This experiment helps us understand that different transformer architectures are designed for different types of language tasks. BERT is not an open-ended text generator, while GPT-2 and FLAN-T5 can generate text.

### How to run:

**`python week10.py`**

If the notebook is being used, run the cells from top to bottom in Jupyter Notebook. The first run may take some time because the pre-trained models need to be downloaded.
