# Ujjwal Singh

I build LLM applications and the tooling around them, mostly in TypeScript (Next.js, Node) and Python (FastAPI). Recently that has meant retrieval (hybrid BM25 and vector search, reranking, citations), checking AI-generated code before it ships, and MCP tools that let coding agents check their own work. I work at [voxomos.ai](https://voxomos.ai) in Noida and I'm open to roles in applied AI and LLM engineering.

## Projects

**[shiprank](https://github.com/ujjwal03333/shiprank)**: grades how ready an AI-built codebase is to ship. A pure-function check engine is shared by a CLI (`npx shiprank`), an MCP server for Claude Code and Cursor, and a Next.js web app. A compile step uses Claude to turn a loose prompt into a structured build brief, then replaces the model's constraints with ones from a stack-aware catalog in code. TypeScript, Turborepo, Supabase, Vitest.

**[hybrid-rag-nextjs](https://github.com/ujjwal03333/hybrid-rag-nextjs)**: hybrid retrieval with cited answers in a LangChain.js app. It has BM25, embedding search, reciprocal rank fusion and a rerank stage, plus an offline eval (recall@k and MRR) that compares the strategies. Built on langchain-ai/langchain-nextjs-template; my changes are listed in the repo.

**[qdrant-hybrid-rag-api](https://github.com/ujjwal03333/qdrant-hybrid-rag-api)**: a FastAPI RAG service on Qdrant. It handles ingestion and chunking, and runs dense and BM25 sparse search in one Qdrant query fused with RRF. It has an optional rerank step, cited answers from a pluggable LLM (any OpenAI-compatible endpoint, or an extractive fallback), Docker Compose and an eval script that compares search modes on a small labelled fixture. Python, pytest with in-memory Qdrant, ruff, mypy --strict.

**[ollama-pdf-rag-chat](https://github.com/ujjwal03333/ollama-pdf-rag-chat)**: chat with your own PDFs locally. Upload, per-page chunking, Ollama embeddings, hybrid search and answers that cite file and page under each reply. Built on jakobhoeg/nextjs-ollama-llm-ui (MIT); my changes are listed in the repo.

**[langgraph-plan-execute-agent](https://github.com/ujjwal03333/langgraph-plan-execute-agent)**: a plan-and-execute agent on LangGraph. It plans a few steps, runs each one with tools (a safe calculator and search over local notes), then writes a cited answer. A tool-call budget across the run keeps it from looping. The graphs are tested offline against a scripted fake model. Built on langchain-ai/react-agent (MIT); my changes are listed in the repo.

**[mcp-docs-search-server](https://github.com/ujjwal03333/mcp-docs-search-server)**: a remote MCP server with OAuth that gives AI clients read-only tools to search and read a folder of Markdown docs, with file and line citations. It's tested with unit tests and a real MCP client over an in-memory transport. Built on modelcontextprotocol/example-remote-server (MIT); my changes are listed in the repo.

## Forks I've contributed to

**[vibe](https://github.com/ujjwal03333/vibe)**, a fork of [brijr/vibe](https://github.com/brijr/vibe): I added auth rate limiting, security headers (then fixed my own CSP, which broke hydration), account data deletion with tests, and a streaming AI SDK chat route tested against a mock model.

My other forks are upstream projects I keep for reading and reference. They contain no work of mine.
