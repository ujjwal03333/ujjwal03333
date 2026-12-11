# Ujjwal Singh

I build LLM applications and the tooling around them, mostly in TypeScript (Next.js, Node). Recently that has meant retrieval (hybrid BM25 and vector search, reranking, citations), checking AI-generated code before it ships, and MCP tools that let coding agents check their own work. I work at [voxomos.ai](https://voxomos.ai) in Noida and I'm open to roles in applied AI and LLM engineering.

## Projects

**[shiprank](https://github.com/ujjwal03333/shiprank)**: grades how ready an AI-built codebase is to ship. A pure-function check engine is shared by a CLI (`npx shiprank`), an MCP server for Claude Code and Cursor, and a Next.js web app. A compile step uses Claude to turn a loose prompt into a structured build brief, then replaces the model's constraints with ones from a stack-aware catalog in code. TypeScript, Turborepo, Supabase, Vitest.

**[hybrid-rag-nextjs](https://github.com/ujjwal03333/hybrid-rag-nextjs)**: hybrid retrieval with cited answers in a LangChain.js app. It has BM25, embedding search, reciprocal rank fusion and a rerank stage, plus an offline eval (recall@k and MRR) that compares the strategies. Built on langchain-ai/langchain-nextjs-template; my changes are listed in the repo.

## Forks I've contributed to

**[vibe](https://github.com/ujjwal03333/vibe)**, a fork of [brijr/vibe](https://github.com/brijr/vibe): I added auth rate limiting, security headers (then fixed my own CSP, which broke hydration), account data deletion with tests, and a streaming AI SDK chat route tested against a mock model.

My other forks are upstream projects I keep for reading and reference. They contain no work of mine.
