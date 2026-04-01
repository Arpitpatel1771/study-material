# LLM Basics

> Deep diving into the "Transformer" architecture and inference optimization.

## Prerequisites
- [Embeddings](ai/embeddings.md) — understanding how text becomes math.

## What Is It?
A **Large Language Model (LLM)** is a deep neural network, typically based on the Transformer architecture, trained on trillions of tokens to predict the next token in a sequence.

## How It Works: The Expert View

### 1. The Transformer Architecture
Unlike older RNNs (Recurrent Neural Networks), Transformers use **Self-Attention**.
- **Query, Key, Value (Q, K, V)**: For every token, the model calculates three vectors. 
  - **Query**: "What am I looking for?"
  - **Key**: "What do I contain?"
  - **Value**: "What information do I offer if matched?"
- The **Attention Score** is $ \text{Softmax}(\frac{QK^T}{\sqrt{d_k}})V $. This allows every token to "weigh" the importance of every other token in the sequence simultaneously.

### 2. The Inference Bottleneck: Memory Bound vs. Compute Bound
LLM inference is almost always **Memory Bandwidth Bound**, not Compute Bound.
- **Weight Loading**: To generate one token, the model must load all its parameters (e.g., 70B parameters for Llama-2-70B) from VRAM to the GPU cores.
- **KV Cache**: To avoid re-calculating the self-attention for previous tokens in a conversation, the model stores their Key and Value vectors in VRAM. This is the **KV Cache**. Large context windows (100k+ tokens) consume massive amounts of VRAM just for this cache.

### 3. Optimization Techniques (The "Senior" Angle)
- **Quantization**: Reducing precision from FP32 (4 bytes) to BF16 (2 bytes), INT8, or even 4-bit (GGUF/EXL2). This allows a 70B model to fit on a single consumer GPU with minimal accuracy loss.
- **Flash Attention**: A clever IO-aware algorithm that calculates attention in blocks, reducing the need to read/write the massive attention matrix to slow HBM (High Bandwidth Memory).
- **Speculative Decoding**: Using a tiny "draft" model (e.g., 1B params) to predict the next few tokens, then using the large "oracle" model (70B) to verify them in a single parallel step.

## Key Concepts
- **Tokens**: Not words. A token is typically ~0.75 words. LLMs use **Byte Pair Encoding (BPE)** to split text into frequent sub-word chunks.
- **Temperature & Top-P**: 
  - **Temperature**: flattens the probability distribution. High = more diverse; Low = greedy/deterministic.
  - **Top-P (Nucleus Sampling)**: Only considers the smallest set of tokens whose cumulative probability exceeds `P`.
- **System Prompts**: High-level instructions that set the "persona" or "safety rails" for the model.

## Tradeoffs
- **Latency vs. Throughput**: Optimizing for one user's response speed vs. optimizing for many users' simultaneous requests.
- **Context Window vs. Cost**: The larger the context, the higher the VRAM usage and the slower the "Time to First Token" (TTFT).

## Interview Angles
- **How to reduce hallucination?**: The answer is **RAG** (Grounding) and **Chain-of-Thought (CoT)** prompting (asking the model to "think step by step").
- **Explain the Transformer**: Focus on the **Attention Mechanism** and how it enables parallel processing of sequences, which RNNs couldn't do.
- **Fine-tuning vs. Prompting**: Fine-tuning is for **form** (tone, style, output format); Prompting/RAG is for **knowledge**.

## Code Example: Simple Softmax for Attention
```python
import numpy as np

def softmax(x):
    e_x = np.exp(x - np.max(x))
    return e_x / e_x.sum(axis=0)

# Dummy Attention Score calculation
# Scores represent how much 'Attention' token A pays to others
scores = np.array([10.5, 1.2, 0.05])
weights = softmax(scores)

print(f"Attention Weights: {weights}")
# Result: [9.99e-01, 8.16e-05, 2.58e-05]
# Notice how the highest score 'dominates' the attention.
```

## Further Reading
- ["Attention Is All You Need" (The Foundation)](https://arxiv.org/abs/1706.03762)
- [Hugging Face: Transformer Architecture](https://huggingface.co/learn/nlp-course/chapter1/1)
- [FlashAttention: Fast and Memory-Efficient Exact Attention](https://arxiv.org/abs/2205.14135)
