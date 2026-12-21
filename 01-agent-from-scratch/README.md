# 01 - Agent from scratch

An AI agent built without any agent library, using a local model with Ollama.


## What I learned

- How to talk to a model with `client.chat()` and what each setting does
- How a tool schema describes a function to the model
- How to write a schema by hand and with Pydantic
- That the model never runs a tool: it asks for it, and my code runs it
- How the agent loop works: ask the model, run the tool, send back the result, repeat

## Files

- `agent_from_scratch.ipynb`: the code
- `additional_explanation.ipynb`: extra notes

## Run it

```bash
ollama pull qwen3.5:2b
python -m venv .venv
.venv\Scripts\python -m pip install ollama pydantic ipykernel
```

Then open the notebook and select the `.venv` kernel.
