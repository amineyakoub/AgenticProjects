# Agentic Projects
 
My learning path for building AI agents.
 
Each folder is a project. I start by building agents from scratch to understand how they work, then move on to libraries like smolagents, LangChain, LangGraph and others.
 
This is not a tutorial. These are my own projects, written while I learn. Along the way, I add comments and notes explaining each step, so I understand what I'm doing and why.
 
Everything runs locally: the models run on my own computer with Ollama, with no paid API or cloud service.
 
## Projects
 
| # | Project | What I'm learning |
|---|---------|-------------------|
| 01 | [Agent from scratch](01-agent-from-scratch/) | Tool calling and the agent loop, using a local model with Ollama |
| 02 | [Intro to smolagents](02-smolagents-library/) | Rebuilding the agent with a library, writing tools with `@tool`, handling tool failures, and comparing model sizes |
 
## Next
 
- OpenAI Agents SDK: structured output, memory and multiple agents
- Agent memory: built from scratch, then with Mem0
- An agent that works on local files
- Multi-agent deep research with MCP
- Fine-tuning a small model for tool calling
- LangChain and LangGraph
 
## Setup
 
- Python 3.10+
- [Ollama](https://ollama.com/) running locally
- Models: `qwen3:8b` (main) and `qwen3.5:2b` (quick tests), on an RTX 3060 with 12 GB
 
Each project has its own folder and its own virtual environment.
 
