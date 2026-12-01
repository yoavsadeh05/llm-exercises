# Optimizer comparison

Fit a scalar to 5 with SGD, Adam, and AdamW. Compare a shared learning rate,
optimizer-specific rates, and what happens when gradients accumulate.

Open `comparison.ipynb` in Colab and run all cells. The notebook plots
squared error and weight by step. A GPU is optional.

Exercise from Mike X Cohen's *A deep understanding of AI language model mechanisms*, Part 2.
