# 01 - Agent from scratch
 
An AI agent built without any agent library, using a local model with Ollama.
 
Based on Hugging Face's [agents from scratch](https://github.com/huggingface/hub-tutorials/blob/main/notebooks/01-agents-from-scratch.ipynb) notebook. I moved it from their paid API to Ollama, so everything runs on my own computer with `qwen3.5:2b`.
 
<p align="center">
  <img src="workflow_ai_agent.png" alt="AI agent workflow" width="550">
</p>
 
## What it does
 
The agent has one tool, `get_temperature`, which returns a temperature for a city. The values are fake: the goal is to understand the loop, not to get real weather.
 
When I ask *"what is the weather in san francisco?"*, the agent:
 
1. Sends my question and the tool schema to the model
2. Gets back a request to call `get_temperature` with `{"city": "San Francisco"}`
3. Runs the function and gets `72`
4. Sends the result back to the model
5. Gets the final answer: *"The temperature in San Francisco is currently 72°F."*
 
## What I learned
 
- How to talk to a model with `client.chat()` and what each setting does (`messages`, `think`, `stream`, `keep_alive`)
- How to stream an answer, and how to show only the model's reasoning with `thinking`
- That the model remembers nothing between calls: it only knows what's in `messages`
- How a tool schema describes a function to the model, and why the descriptions matter
- How to write a schema by hand and with Pydantic
- That the model never runs a tool: it asks for it, and my code runs it
- How the agent loop works: ask the model, run the tool, send back the result, repeat
- How to turn a tool name into a real function with `globals()`, and pass its arguments with `**`
- What changes between Hugging Face and Ollama: no token, `response.message` instead of `choices[0]`, arguments already a dictionary, `tool_name` instead of `tool_call_id`
 
## Limits of this version
 
- No step limit: if the model keeps asking for tools, the loop never ends
- `globals()` lets the model call any function in the notebook, not only the tools
- A tool that crashes stops the agent
- Only one tool, with fake data
 
I'll fix these in the next project.
 
## Files
 
- `agent_from_scratch.ipynb`: the code, step by step
- `additional_explanation.ipynb`: detailed notes on each part
- `workflow_ai_agent.png`: diagram of the agent loop
 
## Run it
 
```bash
ollama pull qwen3.5:2b
python -m venv .venv
.venv\Scripts\python -m pip install ollama pydantic ipykernel
```
 
Then open the notebook, select the `.venv` kernel and run the cells in order.
 
