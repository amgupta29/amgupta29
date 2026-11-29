### Amrit Mohan

Technical Product Owner in Gothenburg, working in applied AI. I build and run LLM systems hands-on, designed to be measured and safe to run: retrieval with evals, and multi-agent workflows with human approval gates.

**Public**

- [**rag**](https://github.com/amgupta29/rag) — Product-spec RAG backend (LangGraph, FastAPI, Qdrant). Four-metric LLM-judge evals including attribution, a golden regression suite that catches cross-product contamination, hybrid dense + keyword retrieval, Langfuse tracing.
- [**n8n-email-cleaner**](https://github.com/amgupta29/n8n-email-cleaner) — n8n workflow that cleans Gmail and Yahoo Mail of spam and promotions and unsubscribes automatically.

**Private — walkthrough on request**

- **Azure DevOps agent harness** — Five least-privilege agents take a work item through investigation, planning, implementation and review to a draft pull request, with a separate documentation role writing each handoff. A human approves every step that changes code or remote state; runs on Cline, Codex CLI or any OpenAI-compatible endpoint.
- **Automated short-video pipeline** — An LLM picks the topic, a separate mandatory safety check re-screens it (the selector's own filter is never trusted alone), and human review gates cover topic, script and post unless auto-publish is on.
