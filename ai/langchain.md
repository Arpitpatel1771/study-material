# LangChain

> Orchestrating LLMs, RAG, and Agents for production-grade GenAI.

## Prerequisites
- [LLM Basics](ai/llm-basics.md)
- [RAG](ai/rag.md)
- [Python Decorators](../python/decorators.md)

## What Is It?
**LangChain** is a framework that provides standardized abstractions for "chaining" various components together to build LLM-powered applications. It handles the "plumbing" of GenAI: prompt management, state, and tool integration.

## How It Works: The Expert View

### 1. LCEL (LangChain Expression Language)
The modern way to build in LangChain. It uses the pipe operator (`|`) to create declarative chains.
- **Under the hood**: Each component in the pipe implements the **Runnable** interface. This automatically provides support for **Async**, **Streaming**, and **Parallel execution** without extra code.

### 2. State & Memory Management
In a stateless API environment, LangChain manages conversation history.
- **Window Memory**: Only keeping the last $N$ messages.
- **Summary Memory**: Using an LLM to summarize the conversation so far, saving tokens while maintaining context.
- **Persistence**: Using Redis or SQL to store session history across user requests.

### 3. Agents (The Reasoning Engine)
Unlike a static chain, an **Agent** uses an LLM to decide a sequence of actions.
- **ReAct Pattern (Reason + Act)**: The agent outputs "Thought: I need to find the weather," then "Action: OpenWeatherMap," then "Observation: 72 degrees."
- **Tool Selection**: How does the model know which tool to use? (It uses **JSON Tool Calling** or structured prompts provided by LangChain).

## Key Concepts (Expert Depth)

### Output Parsing & Pydantic
The hardest part of LLM development is getting structured data (JSON) out of a text-based model. LangChain integrates with **Pydantic** to:
1.  Inject the schema into the prompt.
2.  Parse the raw string into a typed Python object.
3.  Automatically "Retry" or "Fix" the output if the JSON is malformed.

### LangGraph (Advanced Workflows)
For complex, non-linear workflows (e.g., "Try to write code, test it, if it fails, fix it and try again"), standard chains are too limited. **LangGraph** allows you to define these as **State Machines** with cycles.

## When To Use It
- Building multi-step RAG pipelines with reranking.
- Creating "Autonomous Agents" that can interact with your company's internal APIs.
- When you need to swap LLM providers (e.g., OpenAI to Anthropic) with minimal code changes.

## Tradeoffs
- **Abstractions Overload**: LangChain can feel "magical" and hard to debug. Errors often happen deep inside the library.
- **Token Usage**: Agents can be "chatty," making many calls to the LLM and consuming thousands of tokens for a single task.
- **Speed**: The heavy abstractions and multiple LLM calls per task increase latency.

## Interview Angles
- **Chain vs. Agent**: A Chain is a pre-defined path; an Agent is a dynamic pathfinder.
- **How to handle Token Limits?**: Discuss **Summary Memory** and **Retrieval-based memory**.
- **Debugging GenAI**: How do you see what's happening? Mention **LangSmith** (LangChain's tracing and observability platform).

## Code Example: LCEL with Pydantic Parsing
```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import PydanticOutputParser
from pydantic import BaseModel, Field

# 1. Define the desired structure
class Extraction(BaseModel):
    name: str = Field(description="Name of the person")
    age: int = Field(description="Age of the person")

# 2. Setup parser and prompt
parser = PydanticOutputParser(pydantic_object=Extraction)
prompt = ChatPromptTemplate.from_template(
    "Extract info from this text.\n{format_instructions}\n{text}"
)
prompt = prompt.partial(format_instructions=parser.get_format_instructions())

# 3. Create the chain
model = ChatOpenAI(model="gpt-4-turbo")
chain = prompt | model | parser

# 4. Invoke
result = chain.invoke({"text": "John is 30 years old."})
print(type(result)) # <class 'Extraction'>
```

## Further Reading
- [LangChain Expression Language (LCEL) Guide](https://python.langchain.com/docs/expression_language/)
- [Introduction to LangGraph](https://langchain-ai.github.io/langgraph/)
