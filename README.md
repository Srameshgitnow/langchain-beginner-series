# LangChain for Absolute Beginners 🦜🔗

<p align="center">
  <b>A free, hands-on, 6-part tutorial series for learning LangChain from zero to a production-shaped AI agent.</b>
</p>

<p align="center">
  <img alt="License" src="https://img.shields.io/github/license/Srameshgitnow/langchain-beginner-series?color=22C55E">
  <img alt="Python" src="https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white">
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-latest-1C7ED6">
  <img alt="Stars" src="https://img.shields.io/github/stars/Srameshgitnow/langchain-beginner-series?style=social">
  <img alt="Forks" src="https://img.shields.io/github/forks/Srameshgitnow/langchain-beginner-series?style=social">
  <img alt="PRs Welcome" src="https://img.shields.io/badge/PRs-welcome-brightgreen">
</p>

<p align="center">
  <a href="#-series-contents">Series Contents</a> •
  <a href="#-what-youll-be-able-to-build">What You'll Build</a> •
  <a href="#-quickstart">Quickstart</a> •
  <a href="#-faq">FAQ</a> •
  <a href="#-contributing">Contributing</a>
</p>

---

If you've searched **"LangChain tutorial for beginners"**, **"how to build an AI agent with LangChain"**, or **"LangChain RAG tutorial python"** - this repo is written for exactly that starting point. Six short, code-first articles, each one buildable in under 20 minutes, that take you from your first chat model call to a real agent with tools, memory, retrieval-augmented generation (RAG), safety guardrails, and full observability via LangSmith.

No prior AI/ML framework experience required. Basic Python is enough.

## ⭐ Why This Series

- **Code-first, not theory-first** - every article ships working, copy-pasteable Python
- **Built on the current LangChain API** - uses `create_agent`, LCEL, and LangGraph-backed agents, not deprecated patterns you'll find in older tutorials
- **Progressive** - each part builds directly on the last, ending in a genuinely production-shaped agent
- **Covers the full stack** - chains, agents, tools, RAG, memory, middleware/guardrails, and tracing/debugging - most beginner tutorials stop at "hello world" and skip the last three entirely

If this helped you, **please consider starring the repo** ⭐ - it helps other beginners find it, and takes two seconds.

## 📚 Series Contents

| Part | Title | Covers |
|---|---|---|
| [1](part1-what-is-langchain.md) | What Is LangChain & Your First AI-Powered Script | What LangChain is, setup, `init_chat_model`, first mini-agent |
| [2](part2-prompts-models-lcel.md) | Prompts, Models & LCEL Chains | `PromptTemplate`, `ChatPromptTemplate`, the pipe operator, multi-step chains, streaming |
| [3](part3-tools-and-agents.md) | Tools & Building Your First Real Agent | `@tool` decorator, `create_agent`, the agent reasoning loop, Pydantic tool schemas |
| [4](part4-rag.md) | RAG - Teaching Your Agent to Read Documents | Document loading/splitting, embeddings, `InMemoryVectorStore`, retrieval as a tool |
| [5](part5-memory-middleware.md) | Memory & Middleware | `InMemorySaver`, `thread_id` conversation memory, `@before_model`, `HumanInTheLoopMiddleware` |
| [6](part6-langsmith.md) | Debugging & Observing Agents with LangSmith | Enabling tracing, reading a trace tree, tagging/filtering runs, evaluations |

## 🧠 What You'll Be Able to Build

By the end of Part 6, you'll understand how to build an agent that:

- Reasons about which tool to call, and calls it (Part 3)
- Answers questions grounded in your own documents instead of hallucinating (Part 4)
- Remembers earlier turns in a conversation (Part 5)
- Pauses for human approval before sensitive actions like sending an email (Part 5)
- Is fully traceable - every model call and tool call visible end-to-end (Part 6)

## 🚀 Quickstart

```bash
git clone https://github.com/Srameshgitnow/langchain-beginner-series.git
cd langchain-beginner-series
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install langchain langchain-openai langchain-text-splitters langchain-community python-dotenv
```

Add your API key to a `.env` file in the project root:

```
OPENAI_API_KEY=your-key-here
```

Then open [Part 1](part1-what-is-langchain.md) and follow along in order - each article is self-contained but assumes the previous ones.

## 🗺️ Prerequisites

- Basic Python (functions, imports, running a `.py` file)
- An API key from an LLM provider (examples use OpenAI; LangChain supports 1,000+ integrations, so swap in Anthropic, Google, or others if you prefer)

## ❓ FAQ

**Is this series free?**
Yes, entirely - no paywall, no email signup required.

**Does this cover LangGraph?**
Not directly, but `create_agent` (used throughout this series) is built on LangGraph under the hood, so you're already using it. A dedicated LangGraph deep-dive may be added as a follow-up series.

**Is the code up to date?**
Yes - this series uses the current `create_agent`-based LangChain API, not the older `AgentExecutor`/`initialize_agent` patterns you'll see in a lot of 2023-2024 tutorials.

**I found an error or an outdated code snippet - what do I do?**
Please open an issue or a pull request - see [Contributing](#-contributing) below.

## 🤝 Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines - typo fixes, clarifications, and updates for new LangChain releases are all appreciated.

## 📄 License

Released under the [MIT License](LICENSE) - free to use, fork, and adapt for your own learning or teaching.

## 🙋 About

Written by [Ramesh](https://github.com/Srameshgitnow) - full-stack developer, 18+ years in IT, currently building AI-powered developer tooling. Part of a broader beginner-friendly tutorial series that also covers [Python](https://github.com/srameshgitnow/python-for-beginners) and TypeScript.

---

<p align="center">If this series helped you, a ⭐ star goes a long way - thank you!</p>
