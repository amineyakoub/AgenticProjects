# 02 - Intro to smolagents
 
The agent from project 01, rebuilt with [smolagents](https://github.com/huggingface/smolagents), a small agent library from Hugging Face. Everything runs locally with Ollama.
 
Based on Hugging Face's [intro to smolagents](https://github.com/huggingface/hub-tutorials/blob/main/notebooks/02-intro-to-smolagents.ipynb) notebook. I replaced their hosted models with Ollama and skipped the parts that depend on the Hugging Face Hub or paid services (sharing tools on the Hub, Spaces, image generation).
 
## What it does
 
An agent that answers questions about current facts by searching the web. I ask *"Who is the current president of France?"*, the agent searches, reads the results and answers from them.
 
## What I learned
 
- How to connect smolagents to Ollama with `LiteLLMModel`, and why `num_ctx` matters
- That `ToolCallingAgent` runs the same loop I wrote by hand in project 01, and builds the tool schemas for me
- How to write my own tool with `@tool`: smolagents builds the schema from the type hints and the docstring's `Args:` section
- That web search tools fail often: `WebSearchTool` and `DuckDuckGoSearchTool` both returned nothing when the search engines rate-limited me
- That when a tool fails, the model answers from memory and can invent details
- That a tool's error messages steer the model: mine tell it not to guess and to call `final_answer`
- That `instructions` can push the agent to search before answering
- That `max_steps` stops an agent that keeps retrying
- That results vary from run to run, so one run isn't enough to judge an agent
 
## Results
 
Same question, same tool, same instructions:
 
| Model | Steps | What happened |
|---|---|---|
| `qwen3.5:2b` | 3 | Searched, then a format error on `final_answer`, then fixed it |
| `qwen3:8b` | 2 | Searched, then answered correctly the first time |
 
A bigger model follows smolagents' tool-calling format more reliably, so it wastes fewer steps on errors.
 
## Limits of this version
 
- The web search depends on outside search engines, which can block requests for a while
- Only one tool so far
 
## Files
 
- `intro_to_smolagents.ipynb`: the code and the runs
- `additional_explanations.ipynb`: detailed notes on each part
 
## Run it
 
```bash
ollama pull qwen3:8b
python -m venv .venv
.venv\Scripts\python -m pip install "smolagents[litellm]" ddgs ipykernel
```
 
Then open the notebook, select the `.venv` kernel and run the cells in order. Leave a few minutes between runs that search the web, to avoid being rate-limited.
 
