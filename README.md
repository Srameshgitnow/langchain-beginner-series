# LangChain for Absolute Beginners

A 6-part hands-on tutorial series for learning LangChain from scratch — from your first chat model call to a production-shaped agent with memory, RAG, guardrails, and full observability.

## Series Contents

| Part | Title | Covers |
|---|---|---|
| [1](part1-what-is-langchain.md) | What Is LangChain & Your First AI-Powered Script | What LangChain is, setup, `init_chat_model`, first mini-agent |
| [2](part2-prompts-models-lcel.md) | Prompts, Models & LCEL Chains | `PromptTemplate`, `ChatPromptTemplate`, the `\|` pipe operator, multi-step chains, streaming |
| [3](part3-tools-and-agents.md) | Tools & Building Your First Real Agent | `@tool` decorator, `create_agent`, the agent reasoning loop, Pydantic tool schemas |
| [4](part4-rag.md) | RAG — Teaching Your Agent to Read Documents | Document loading/splitting, embeddings, `InMemoryVectorStore`, retrieval as a tool |
| [5](part5-memory-middleware.md) | Memory & Middleware | `InMemorySaver`, `thread_id` conversation memory, `@before_model`, `HumanInTheLoopMiddleware` |
| [6](part6-langsmith.md) | Debugging & Observing Agents with LangSmith | Enabling tracing, reading a trace tree, tagging/filtering runs, evaluations |

## Prerequisites

- Basic Python
- An API key from an LLM provider (examples use OpenAI, but LangChain supports 1,000+ integrations)

## How to Follow Along

Each part is self-contained but builds on the previous one. Clone this repo and work through the parts in order:

```bash
git clone https://github.com/<your-username>/langchain-beginner-series.git
cd langchain-beginner-series
python -m venv venv
source venv/bin/activate
pip install langchain langchain-openai langchain-text-splitters langchain-community python-dotenv
```

Add your API key to a `.env` file:

```
OPENAI_API_KEY=your-key-here
```

## License

Feel free to use these tutorials and code samples for learning. Attribution appreciated but not required.
