# RAG (Retrieval-Augmented Generation)

> The architectural standard for grounding LLMs in factual, private data.

## Prerequisites
- [LLM Basics](ai/llm-basics.md)
- [Vector Databases](ai/vector-databases.md)
- [Embeddings](ai/embeddings.md)

## What Is It?
**RAG** is a framework that retrieves relevant documents from an external knowledge base and provides them as context to an LLM to generate more accurate and grounded responses.

## Why Does It Exist?
LLMs are "frozen" in time at their training cutoff and are prone to hallucinations. RAG provides a "plug-and-play" way to give models access to real-time data or private proprietary information without expensive retraining or fine-tuning.

## How It Works: The Advanced Pipeline

### 1. The Retrieval Stage
- **Hybrid Search**: Combining **Semantic Search** (Embeddings) with **Keyword Search** (BM25). This handles both abstract queries ("How do I fix my internet?") and specific jargon ("Error code PX-901").
- **Reranking (The Secret Sauce)**: Vector search is "approximate." A **Reranker** (a smaller, cross-encoder model) takes the Top-100 results and does a more expensive, high-quality re-evaluation to find the absolute best Top-5 to send to the LLM.

### 2. The Augmentation Stage
- **Context Stuffing**: Placing the retrieved text into the prompt.
- **Lost in the Middle**: Research shows LLMs are better at using context at the very beginning or very end of a prompt. Expert RAG systems re-order context chunks to put the most relevant ones in these "high-attention" zones.

### 3. The Generation Stage
- The LLM acts as a **Reasoning Engine** that synthesizes the provided context into a natural language answer.

## Key Concepts (Expert Depth)
- **Query Decomposition**: Breaking a complex question into 3-4 smaller sub-questions, retrieving context for each, and then merging the results.
- **Hypothetical Document Embeddings (HyDE)**: Instead of embedding the user's *question*, you ask an LLM to generate a "fake" answer, embed *that*, and use it to search. This works because "answer-to-answer" vector similarity is often higher than "question-to-answer."
- **Self-RAG**: Training a model to output special tokens like `[Retrieve]` or `[Critique]` to decide when it needs to look up more info or when the retrieved context is irrelevant.

## When To Use It
- Customer support bots for specific products.
- Legal/Medical document analysis.
- Internal company wikis.

## Tradeoffs
- **Retrieval Noise**: If your search returns "trash," the LLM will generate "trash" (Garbage In, Garbage Out).
- **Latency**: RAG adds two network hops (Vector DB + Reranker) and a larger prompt (more tokens = slower generation).
- **Context Window Limits**: You can't just send 1,000 documents; you must pick the most relevant few.

## Interview Angles
- **RAG vs. Fine-tuning**: 
  - **Fine-tuning**: Teaching a model a new *language* or *format* (e.g., "Talk like a pirate").
  - **RAG**: Giving a model a new *textbook* (e.g., "Here are our latest pricing tables").
- **How to evaluate RAG?**: Use the **RAG Triad**:
  1. **Context Relevance**: Was the retrieved context actually useful?
  2. **Faithfulness**: Did the LLM stick to the context (no hallucination)?
  3. **Answer Relevance**: Did it actually answer the user's question?
- **Small vs. Large Models**: Can you do RAG with a tiny model (7B)? Yes, as long as the retrieval is high-quality. The LLM only needs to be smart enough to summarize the context.

## Code Example: Hybrid Search Logic
```python
def hybrid_search(query, k=5):
    # 1. Semantic Search (Dense)
    semantic_results = vector_db.search(query, limit=k*2)
    
    # 2. Keyword Search (Sparse/BM25)
    keyword_results = elasticsearch.search(query, limit=k*2)
    
    # 3. Reciprocal Rank Fusion (RRF)
    # A standard algorithm to merge two different ranking systems
    combined_scores = {}
    for rank, doc in enumerate(semantic_results):
        combined_scores[doc.id] = combined_scores.get(doc.id, 0) + 1/(rank + 60)
        
    for rank, doc in enumerate(keyword_results):
        combined_scores[doc.id] = combined_scores.get(doc.id, 0) + 1/(rank + 60)
        
    # Return top K sorted by fused score
    return sorted(combined_scores.items(), key=lambda x: x[1], reverse=True)[:k]
```

## Further Reading
- [RAG Survey Paper (2024 Update)](https://arxiv.org/abs/2312.10997)
- [LangChain: Advanced Retrieval Strategies](https://python.langchain.com/docs/modules/data_connection/retrievers/)
