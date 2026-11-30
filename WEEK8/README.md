# Week 8 – Scaled Dot-Product Attention and Multi-Head Attention

## Overview
This week's task focuses on understanding and implementing the attention mechanism using Python and PyTorch. The main aim is to learn how a model identifies important information from input data using attention scores.

The implementation covers two important concepts: Scaled Dot-Product Attention and Multi-Head Attention, which are widely used in Transformer-based models.

## Concepts Covered

### 1. Scaled Dot-Product Attention
Implemented the scaled dot-product attention mechanism using Query (Q), Key (K), and Value (V) matrices.

The implementation includes:
- Calculating attention scores using Query and Key.
- Scaling the scores using the square root of the key dimension.
- Applying a causal mask when required.
- Using Softmax to convert scores into attention weights.
- Multiplying attention weights with the Value matrix to get the final output.

### 2. Multi-Head Attention
Implemented a Multi-Head Attention module using PyTorch's `nn.Module`.

The implementation includes:
- Generating Query, Key, and Value using linear layers.
- Splitting the embeddings into multiple attention heads.
- Applying scaled dot-product attention to each head.
- Combining the outputs of all attention heads.
- Applying a final linear projection to get the output.

## Technologies Used
- Python
- PyTorch
- Math module

## Project Structure

```text
week-8/
│
├── main.py
└── requirements.txt
```

## How to Run

1. Clone or download the repository.
2. Open the project folder.
3. Install the required library:

   ```bash
   pip install -r requirements.txt
   ```

4. Run the Python file:

   ```bash
   python main.py
   ```

## Output
The program displays:
- Query, Key, and Value tensor shapes.
- Attention weights and attention output.
- Output shape of scaled dot-product attention.
- Multi-head attention weights shape.
- Final multi-head attention output and its shape.

## Learning Outcome
Through this task, I learned how attention works internally and how Query, Key, and Value are used to calculate attention. I also understood how multiple attention heads can process information in parallel and combine their results.

This helped me get a better understanding of the attention mechanism used in Transformer architectures.

---

## Conclusion
Through this task, I gained a practical understanding of how attention mechanisms work in Transformer models. I successfully implemented Scaled Dot-Product Attention and Multi-Head Attention using PyTorch. I also learned how Query, Key, and Value are used to calculate attention weights, how causal masking works, and how multiple attention heads process information simultaneously. Overall, this task helped me understand the basic working of attention mechanisms and their importance in deep learning.
