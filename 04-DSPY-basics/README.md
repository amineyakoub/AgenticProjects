# 04 - DSPy basics

Learning DSPy: instead of writing prompts by hand, I describe each task with a **signature** (its inputs, outputs and instructions), and DSPy writes the prompt. Then I connect several steps with normal Python to build bigger programs.

Everything runs locally with `qwen3:8b` on Ollama.

## Parts

| # | Folder | What I'm learning |
|---|--------|-------------------|
| 01 | [Prompting basics](01-prompting-basics/) | Signatures, input and output fields, `dspy.Predict` and `ChainOfThought`, typed outputs with Pydantic |
| 02 | [Multi-step flows](02-multi-step-flows/) | Connecting steps: chains, loops with a critic, branches on a judge's score, parallel calls with `asyncio`, comparative judges, `dspy.Refine` and reflection |
| 03 | Calendar agent *(next)* | Typed signatures on real emails, a module that adds events to a calendar, a ReAct agent, and `dspy.RLM` for long inputs |
| 04 | Evaluation *(planned)* | Measuring a DSPy program with metrics |
| 05 | Tools *(planned)* | DSPy programs that call tools |
| 06 | RAG *(planned)* | Retrieval with local embeddings |

### 02 - Multi-step flows

| Notebook | Pattern |
|----------|---------|
| `01_sequential_chain.ipynb` | query → idea → joke: each step's output is the next step's input |
| `02_iterative_refinement.ipynb` | a critic gives feedback, and the joke is rewritten over several rounds |
| `03_conditional_branching.ipynb` | a judge's score decides what happens next, then parallel ideas ranked by a comparative judge, then the same with `dspy.Refine` |
| `04_reflection.ipynb` | everything combined, with the model improving its own draft |
| `additional_explanations.ipynb` | my notes comparing the four patterns and what I learned |

Main takeaway: more steps don't automatically give better results. Each pattern is only as good as what judges quality: a critic, a judge or a Python check.

## Setup

```powershell
cd 04-DSPY-basics
python -m venv .venv
.venv\Scripts\activate
pip install dspy ipykernel
```

Model: `qwen3:8b`, set up with:

```python
dspy.configure(lm=dspy.LM("ollama_chat/qwen3:8b", api_base="http://localhost:11434", api_key=""))
```

