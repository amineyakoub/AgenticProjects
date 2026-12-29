# Agentic Projects

My learning path for building AI agents.

Each folder is a project. I start by building agents from scratch to understand how they work, then move on to libraries like smolagents, the OpenAI Agents SDK, DSPy, LangChain, LangGraph and others.

This is not a tutorial. These are my own projects, written while I learn. Along the way, I add comments and notes explaining each step, so I understand what I'm doing and why.

Everything runs locally: the models run on my own computer with Ollama, with no paid API or cloud service. The only optional exception is tracing in project 03, which can send run records to OpenAI's free dashboard.

## Projects

| # | Project | What I'm learning |
|---|---------|-------------------|
| 01 | [Agent from scratch](01-agent-from-scratch/) | Tool calling and the agent loop, using a local model with Ollama |
| 02 | [Intro to smolagents](02-smolagents-library/) | Rebuilding the agent with a library, writing tools with `@tool`, handling tool failures, and comparing model sizes |
| 03 | [OpenAI Agents SDK](03-OpenAI-Agent-SDK/) | Connecting the SDK to Ollama, tracing, structured output, handoffs vs agents as tools, tools with a real weather API, and sessions |
| 04 | [DSPy basics](04-DSPY-basics/) *(in progress)* | Describing tasks with signatures instead of writing prompts, then connecting steps into chains, loops, branches, parallel calls and judges |

## Next

- DSPy: a calendar agent, evaluation, tools and RAG
- Agent memory from scratch: episodic, semantic and procedural memory
- Mem0 with Ollama, compared with my own version
- An agent that works on local files, safely
- Multi-agent deep research with MCP
- Prompt optimization with DSPy and GEPA
- Fine-tuning a small model, compared with prompt optimization on the same task
- LangChain, LangGraph and Temporal

Later, a research track:

- Evaluating agents: finding out why they succeed or fail
- Post-training small models for multi-turn agents, with SFT and reinforcement learning
- Making that training faster and cheaper on my own GPU
- Learning context and memory management instead of designing it by hand
- Proactive agents that notice needs the user hasn't stated

## Setup

- Python 3.10+
- [Ollama](https://ollama.com/) running locally
- Models: `qwen3:8b` (main) and `qwen3.5:2b` (quick tests), on an RTX 3060 with 12 GB

Each project has its own folder and its own virtual environment.