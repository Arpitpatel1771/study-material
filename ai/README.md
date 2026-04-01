# AI & Machine Learning for Backend Developers

> A roadmap for transitioning from traditional "If/Else" logic to probabilistic AI systems.

## The Big Picture
As a backend developer, you are used to **deterministic** systems: `Input A + Function B = Output C`. 
AI is **probabilistic**: `Input A + Model B = Likely Output C (with 95% confidence)`.

To master this domain, you need to understand three layers:
1.  **The Data (Embeddings)**: How we turn human language into math that computers can process.
2.  **The Brain (LLMs)**: How models like GPT-4 "reason" and generate text.
3.  **The Application (RAG & LangChain)**: how we connect these brains to our own private data and APIs.

## Learning Path
1.  [LLM Basics](ai/llm-basics.md) — The "What" and "Why."
2.  [Embeddings](ai/embeddings.md) — The "How" of data representation.
3.  [Vector Databases](ai/vector-databases.md) — The "Where" of AI storage.
4.  [RAG](ai/rag.md) — Connecting the dots.
5.  [LangChain](ai/langchain.md) — Building the application.

## Key Shift in Thinking
- **From Strings to Vectors**: We no longer compare strings like `"apple" == "apple"`. we compare how "near" two concepts are in a multi-dimensional space.
- **From Logic to Prompts**: Instead of writing code to handle every edge case, we "guide" the model with natural language.
- **Latency is King**: LLM calls are slow (seconds, not milliseconds). Your backend architecture must account for this (Async, Streaming, Queues).
