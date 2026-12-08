# BERT vs GPT-2: Attention Visualization

The main objective of this experiment is to **understand how attention works in BERT and GPT-2** by viewing their attention weights.

In this program, we use two pre-trained transformer models:

1. **BERT** → Reads the input text and can use context from both the left and right sides of a token.
2. **GPT-2** → Processes text from left to right and attends to the previous tokens.

The program uses the following Python libraries:

1. **`torch`** → Used to run the models.
2. **`transformers`** → Used to load the pre-trained BERT and GPT-2 models.
3. **`matplotlib`** and **`seaborn`** → Used to display attention weights as heatmaps.

Install the required packages using:

**`python -m pip install torch transformers matplotlib seaborn`**

### In the program:

1. Loads the BERT and GPT-2 tokenizers and models.
2. Takes a sentence from the user.
3. Converts the sentence into tokens.
4. Extracts the attention weights from the selected layer and attention head.
5. Displays the attention weights as heatmaps for both models.
6. Prints the token lists and attention tensor shapes.

The heatmaps help us see which tokens are attending to other tokens. This makes it easier to understand the difference between BERT's bidirectional attention and GPT-2's left-to-right attention.

### How to run:

**`python week9.py`**

If the code is saved with a different filename, use that filename in the command. Enter a sentence when the program asks for one. The first run may take some time because the pre-trained models need to be downloaded.
