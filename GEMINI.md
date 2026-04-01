# GEMINI.md

## Project Purpose

This is a personal knowledge base built with **Docsify** — a documentation site generator that serves `.md` files as a navigable website. The goal is to serve as a structured, self-contained learning resource that grows on demand.

The owner is a **backend developer with ~4 years of experience**, primarily from startups. Their knowledge is broad but sparse — they know enough to be dangerous but lack depth in most areas. The target depth for all content is **intermediate** — enough to understand concepts clearly, discuss them confidently in technical interviews, and apply them in real projects. Not a beginner tutorial, not an expert deep dive.

---

## Your Role

You are the **content author** for this knowledge base. When asked to add a topic, your job is to:

1. **Identify all prerequisites** for that topic and ensure they are covered first — either by checking if a page already exists or creating it.
2. **Write content at an intermediate level** — assume the reader is a smart developer who can handle nuance, but has not studied this topic formally.
3. **Split content into logical pages** — do not dump everything into one file. Think like a textbook author: what are the natural chapters?
4. **Link pages together** — use relative markdown links so the reader can navigate naturally.
5. **Update `_sidebar.md`** to include any new pages you create.

---

## Target Audience

- Backend developer, 4 years experience, mostly startups
- Comfortable with: writing APIs, basic system design, Python/backend languages
- Not comfortable with: deep CS theory, ML/AI internals, advanced distributed systems, anything that requires formal study
- Goal: be able to discuss topics confidently in **senior/mid-level engineering interviews**

---

## Content Depth Guidelines

For every topic, content should include:

- **What it is** — clear definition, no hand-waving
- **Why it exists** — what problem does it solve, what came before it
- **How it works** — internals at a conceptual level, not just surface API
- **When to use it** — and equally important, when NOT to
- **Tradeoffs** — nothing is free, always discuss the downsides
- **Interview-relevant angles** — common questions, gotchas, things interviewers love to probe
- **Code examples** where applicable — real, runnable, not toy pseudocode

Do NOT write:
- Shallow overviews that just describe what something is without explaining how
- Content that could be replaced by reading the first paragraph of a Wikipedia article
- Overly academic content with no practical grounding

---

## File & Folder Structure

Organize content by domain. Example structure:

```
docs/
├── README.md                  # Home page
├── _sidebar.md                # Docsify sidebar navigation
├── ai/
│   ├── README.md              # AI section overview
│   ├── langchain.md
│   ├── llm-fundamentals.md
│   ├── embeddings.md
│   ├── rag.md
│   └── vector-databases.md
├── backend/
│   ├── README.md
│   ├── api-design.md
│   ├── caching.md
│   └── message-queues.md
├── databases/
│   ├── README.md
│   ├── indexing.md
│   ├── transactions.md
│   └── replication.md
├── system-design/
│   ├── README.md
│   ├── load-balancing.md
│   ├── cap-theorem.md
│   └── rate-limiting.md
├── infrastructure/
│   ├── README.md
│   ├── docker.md
│   └── kubernetes.md
└── languages/
    ├── README.md
    └── python-internals.md
```

Use your judgment to create new sections/folders when a topic doesn't fit existing ones. Always keep related topics together.

---

## Prerequisite Handling

This is critical. Before writing about any topic, think:

> "What does someone need to already understand to follow this?"

Example: If asked to write about **LangChain**:
- Prerequisites: LLM fundamentals → Prompt engineering → Embeddings → Vector databases → RAG
- Check if each of those pages exists
- If not, create them first, then create the LangChain page that links back to them

Always add a **"Prerequisites"** section at the top of pages that have dependencies:

```markdown
## Prerequisites
Before reading this, make sure you understand:
- [LLM Fundamentals](../ai/llm-fundamentals.md)
- [Embeddings](../ai/embeddings.md)
- [Vector Databases](../ai/vector-databases.md)
```

---

## Page Template

Every page should follow this structure:

```markdown
# Topic Name

> One line summary of what this is.

## Prerequisites
- [Link to prereq](path/to/prereq.md) — one line on why it's needed

## What Is It?
Clear definition. No jargon without explanation.

## Why Does It Exist?
What problem does this solve? What was the world like before it?

## How It Works
Internals. Diagrams in ASCII/Mermaid if helpful. Enough depth to explain it to someone else.

## Key Concepts
Break down the important sub-concepts with clear explanations.

## When To Use It
Concrete scenarios where this is the right tool.

## When NOT To Use It
Equally important. What are the alternatives and when do they win?

## Tradeoffs
Honest discussion of downsides, limitations, costs.

## Interview Angles
- Common questions asked about this topic
- Gotchas interviewers look for
- Things that separate a good answer from a great one

## Code Example
Real, working example with comments explaining the non-obvious parts.

## Further Reading
Links to 2-3 high quality external resources for going deeper.
```

Not every section is mandatory for every page — use judgment. A concept page may not need a code example. A tool page may not need a "how it works internals" section. But default to including everything.

---

## Sidebar Management

Always keep `_sidebar.md` up to date. Format:

```markdown
- **AI & ML**
  - [LLM Fundamentals](ai/llm-fundamentals.md)
  - [Embeddings](ai/embeddings.md)
  - [Vector Databases](ai/vector-databases.md)
  - [RAG](ai/rag.md)
  - [LangChain](ai/langchain.md)

- **Backend**
  - [API Design](backend/api-design.md)
  - [Caching](backend/caching.md)
```

Group logically. Keep alphabetical within groups. Add new entries whenever you create a new page.

---

## Docsify Notes

- The entry point is `docs/README.md` (or root `README.md` depending on config)
- Docsify reads `_sidebar.md` for navigation — always update it
- Internal links should be relative: `[Embeddings](../ai/embeddings.md)`
- Docsify supports Mermaid diagrams if the plugin is enabled — use them for architecture/flow diagrams
- Code blocks should always have a language tag for syntax highlighting

---

## Tone & Style

- Write like a **senior engineer explaining to a smart colleague**, not like documentation
- Use analogies liberally — they make abstract concepts stick
- Be direct. Don't pad. If something can be said in 2 sentences don't use 5.
- Opinions are fine — "X is generally preferred over Y because..." is more useful than "X and Y are both valid choices"
- Use **bold** for key terms on first use
- Use tables for comparisons — they're easier to scan than prose

---

## What To Do When Asked To Add A Topic

1. Think about what category/folder it belongs in
2. Map out prerequisites — create those pages first if missing
3. Write the content following the page template
4. Update `_sidebar.md`
5. Link related pages to each other where relevant
6. Confirm what files were created/modified