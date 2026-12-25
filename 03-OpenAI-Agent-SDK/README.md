# 03 - OpenAI Agents SDK

Agents built with the [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/), running on a local model with Ollama instead of OpenAI's models.

Based on Hugging Face's [OpenAI Agents SDK](https://github.com/huggingface/hub-tutorials/blob/main/notebooks/03-openai-agents-sdk.ipynb) notebook. I replaced their hosted models with Ollama, skipped OpenAI's built-in tools, which only work with OpenAI's models, and added my own weather tools with a real API.

## What it does

- A **haiku agent** with a simple tool, to test the connection to Ollama
- A **calendar extractor** that returns a Pydantic object instead of text
- A **multi-agent tutor system**, built two ways: a triage agent that hands off to a history or math tutor, and a manager agent that calls them as tools
- A **weather agent** with two tools that work together: one turns a city into coordinates, the other gets the current weather from [Open-Meteo](https://open-meteo.com/)
- An agent with **conversation memory**, saved in a SQLite database

## What I learned

- How to connect the SDK to Ollama with `AsyncOpenAI` and `OpenAIChatCompletionsModel`, since Ollama understands OpenAI's format at `localhost:11434/v1`
- The difference between OpenAI's Chat Completions and Responses formats, and why OpenAI's built-in tools don't work locally
- That `Agent` only describes an agent, `Runner.run` runs the loop, and `await` waits for it without blocking
- How tracing works, how to send traces to OpenAI's dashboard with a key kept in `.env`, and why tracing stays off until the kernel restarts
- How structured output works with `output_type`, and that the model only fills the fields I define
- The two multi-agent architectures, handoffs and agents as tools, and how they look in a trace
- How to write tools with `@function_tool`, and when to use `async def`
- What a `TypedDict` really is: a description of a dictionary, not an object
- That a tool should process the API's data itself and send the model only a short, clear result
- That a tool can fail depending on how the model phrases its input: `"San Francisco, USA"` broke the geocoding API, while `"San Francisco"` worked
- How sessions work, like the `messages` list from project 01, and that `SQLiteSession` keeps nothing after a restart without `db_path`

## Results

| Test | `qwen3.5:2b` | `qwen3:8b` |
|---|---|---|
| Haiku agent | Called the tool, but answered in one line | Called the tool and wrote a haiku |
| Calendar extraction | Not tested | All fields correct, including the time |
| Handoff routing | Not tested | Routed the history question correctly |
| Weather, two tools | Not tested | Worked, but failed sometimes on San Francisco |

## Limits of this version

- OpenAI's built-in tools (web search, code interpreter, file search...) don't work with local models
- `fetch_coordinate` still needs a proper "city not found" message and a retry without the country
- Streaming from the original notebook isn't done yet

## Files

- `openai-agents-sdk.ipynb`: the code and the runs
- `additional_explanations.ipynb`: detailed notes on each part
- `trace_example.png`, `handoffs_trace.png`, `manager_trace.png`: traces from OpenAI's dashboard

## Run it

```bash
ollama pull qwen3:8b
python -m venv .venv
.venv\Scripts\python -m pip install openai-agents httpx python-dotenv nest-asyncio ipykernel
```

Then open the notebook, select the `.venv` kernel and run the cells in order.

Tracing is optional. Without an OpenAI key, turn it off with `set_tracing_disabled(True)`. To use it, put `OPENAI_API_KEY=sk-...` in a `.env` file in this folder, which is excluded from Git.
