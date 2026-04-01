# Embeddings

> Turning the "fuzziness" of human language into the precision of high-dimensional math.

## Prerequisites
- [DSA Fundamentals](../problem-solving/dsa-fundamentals.md) — specifically Hash Maps and Search.

## What Is It?
An **Embedding** is a list of numbers (a vector) that represents the **semantic meaning** of a piece of data. It maps discrete tokens into a continuous vector space where distance correlates with semantic similarity.

## Why Does It Exist?
Traditional keyword search (TF-IDF, BM25) is limited by syntax. "What is the price of that car?" and "How much does that vehicle cost?" have zero word overlap but identical intent. Embeddings solve this by representing concepts in a multi-dimensional "meaning space."

## How It Works: The Internals

### 1. Vector Space
Embeddings exist in high-dimensional spaces (e.g., 1536 for OpenAI's `text-embedding-3-small`). Each dimension captures a specific abstract feature learned during training.

### 2. Distance Metrics (The Math)
To find similarity, we calculate the proximity of two vectors:
- **Cosine Similarity**: $ \frac{A \cdot B}{\|A\| \|B\|} $. Measures the *angle* between vectors. Most common for text because it is invariant to the length of the document.
- **Euclidean Distance (L2)**: $ \sqrt{\sum (a_i - b_i)^2} $. Measures the straight-line distance. Used when the magnitude of the vectors matters.
- **Inner Product (IP)**: $ A \cdot B $. Fastest to compute, often used with normalized vectors.

### 3. Vector Indexing (Expert Depth)
Searching through millions of 1536-dim vectors linearly is $O(N \times D)$, which is too slow. We use **Approximate Nearest Neighbor (ANN)** algorithms:
- **HNSW (Hierarchical Navigable Small World)**: A graph-based index where nodes are connected to neighbors. It provides extremely high recall and low latency by navigating from coarse layers to fine layers.
- **IVF (Inverted File Index)**: Groups vectors into clusters (Voronoi cells). At query time, we only search the clusters closest to the query vector.
- **Product Quantization (PQ)**: A compression technique that breaks vectors into sub-vectors and quantizes them, reducing memory usage by 10x-100x at the cost of slight accuracy.

## Key Concepts
- **Dimensionality Reduction**: Using PCA or t-SNE to visualize high-dim vectors in 2D/3D.
- **Contextual Embeddings**: Modern models (BERT, GPT) generate different embeddings for the word "bank" depending on whether it's a "river bank" or a "federal bank."
- **Overfitting**: When an embedding model is too specific to its training data and fails to generalize to your domain's jargon.

## When To Use It
- **Semantic Search**: Beyond keywords.
- **Cross-Modal Retrieval**: Using a text query to find an image (CLIP models).
- **Anomaly Detection**: Identifying data points that lie far from the "normal" clusters.

## Tradeoffs
- **Cold Start**: If you change your model, you must re-calculate and re-index every single vector in your DB.
- **Cost**: Embedding models (via API) and Vector DBs (due to high RAM requirements for HNSW) are expensive.
- **Black Box**: It is impossible to manually "tune" why the model thinks "Python" is closer to "Ruby" than "Snake" in a specific context.

## Interview Angles
- **Keyword vs. Semantic**: A great answer explains **Hybrid Search**—combining BM25 (exact keyword match) with Embeddings (semantic intent) to get the best of both worlds.
- **Scalability**: How do you handle 1 billion vectors? Mention **Vector Quantization** and **Disk-based indexing** (like Vamana/DiskANN).
- **Model Choice**: Explain the difference between **Dense Embeddings** (standard) and **Sparse Embeddings** (SPLADE), which are better at keyword-heavy tasks.

## Code Example
```python
import numpy as np

def cosine_similarity(v1, v2):
    return np.dot(v1, v2) / (np.linalg.norm(v1) * np.linalg.norm(v2))

# Imagine these are fetched from an embedding model
vector_apple = np.array([0.12, 0.45, 0.98, ...]) # Simplified
vector_fruit = np.array([0.15, 0.40, 0.92, ...])
vector_iphone = np.array([0.88, 0.12, 0.05, ...])

similarity_food = cosine_similarity(vector_apple, vector_fruit)
similarity_tech = cosine_similarity(vector_apple, vector_iphone)

print(f"Similarity to fruit: {similarity_food:.4f}")
print(f"Similarity to tech: {similarity_tech:.4f}")
```

## Further Reading
- [HNSW Explained (Pinecone)](https://www.pinecone.io/learn/series/faiss/hnsw/)
- [Facebook AI Similarity Search (FAISS) Library](https://github.com/facebookresearch/faiss)
