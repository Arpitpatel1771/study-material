# Vector Databases

> The long-term memory for GenAI applications.

## Prerequisites
- [LLM Basics](../ai/llm-basics.md) — specifically the concept of **Embeddings**.
- [DSA Fundamentals](../problem-solving/dsa-fundamentals.md) — specifically Hash Maps and Search.

## What Is It?
A **Vector Database** is designed to store, index, and search through high-dimensional vectors (embeddings). Unlike relational databases that match keywords or exact values, vector databases perform **Similarity Search**.

## Why Does It Exist?
LLMs have limited context windows and "cutoff dates." To give them access to private data or recent news, we need to find relevant information from a massive dataset and feed it to the LLM. Searching text for keywords is brittle; searching vectors for *meaning* is robust.

## How It Works
1.  **Indexing**: Data is converted into vectors and stored using algorithms like **HNSW** (Hierarchical Navigable Small World) or **IVF** (Inverted File Index).
2.  **Distance Metrics**: To find how similar two vectors are, we use math:
    - **Cosine Similarity**: Measures the angle between vectors (ignores magnitude). Most common for text.
    - **Euclidean Distance (L2)**: Measures the straight-line distance between points.
    - **Dot Product**: Measures both angle and magnitude.

## Key Concepts
- **Approximate Nearest Neighbor (ANN)**: Searching billions of vectors exactly is too slow. ANN algorithms provide "close enough" results incredibly fast.
- **Metadata Filtering**: Combining vector search with traditional filters (e.g., "Find docs similar to X, but only from the year 2023").

## When To Use It
- **RAG (Retrieval-Augmented Generation)**: Giving LLMs access to your private docs.
- **Recommendation Systems**: "Users who liked this also liked..."
- **Image/Audio Search**: Finding similar media based on visual/auditory features.

## Tradeoffs
- **Cost**: Specialized vector DBs (Pinecone, Weaviate) can be expensive.
- **Accuracy vs. Speed**: ANN is "approximate"—you might miss the absolute best match for the sake of millisecond performance.
- **Complexity**: Managing an extra database and keeping embeddings in sync with the source data.

## Interview Angles
- **Why not just use SQL `LIKE`?**: Explain that `LIKE` finds exact characters, while vector search finds *semantic meaning* (e.g., "king" is near "queen" but not "kind").
- **Cosine vs. Euclidean**: When to use which? (Cosine is best for text where length of the document shouldn't change its meaning).
- **Popular Players**: Be able to name a few: Pinecone (SaaS), Weaviate (Open Source), Milvus, or even pgvector (PostgreSQL extension).

## Further Reading
- [Pinecone: What is a Vector Database?](https://www.pinecone.io/learn/vector-database/)
- [Weaviate: Vector Embeddings Explained](https://weaviate.io/blog/vector-embeddings-explained)
