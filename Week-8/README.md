
# SCALED DOT-PRODUCT ATTENTION AND MULTI-HEAD ATTENTION

The main objective of this experiment is to **understand how the attention mechanism works in Transformer models** using Python and PyTorch.

In this experiment, we implement two types of attention:

1. **Scaled Dot-Product Attention** → Calculates attention scores using Query (Q), Key (K), and Value (V). It helps the model identify which parts of the input are important.
2. **Multi-Head Attention** → Uses multiple attention heads to learn different relationships between input tokens.

The program uses the following:

1. **`torch`** → Used for tensor operations and implementing attention.
2. **`math`** → Used to calculate the scaling factor.

Install the required package using:

**`python -m pip install -r requirements.txt`**

Before running the program, activate the virtual environment.

### In the `main.py` program:

1. Creates random Query, Key, and Value tensors.
2. Calculates attention scores.
3. Applies scaling and softmax to calculate attention weights.
4. Multiplies attention weights with Value to generate the output.
5. Implements Multi-Head Attention using PyTorch.
6. Splits the input into multiple attention heads and combines their outputs.
7. Displays attention weights, output values, and tensor shapes.

The program also includes causal masking, which prevents a token from attending to future tokens when enabled.

### How to run:

**`python main.py`**

The output displays the results of Scaled Dot-Product Attention and Multi-Head Attention.
