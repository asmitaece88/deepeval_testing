### for checking the various test cases

## 1.
File: `evals/test_TaskCompletion.py`

**Concept:** Task Completion checks whether the agent actually did what the user asked.
An LLM judge (GPT-4o) reads the question and the agent's answer, then gives a score from 0 to 1.

#### What the test does
1. Sends "Where is my order ORD-1042?" to `support_agent` (Claude) in `agent_instrumented.py`.
2. Puts the question and the agent's reply into an `LLMTestCase`.
3. Scores it with `TaskCompletionMetric(threshold=0.7, model="gpt-4o")`.

No `expected_output` is needed for this metric.

#### Before running
`.env` in the project root needs:
- `ANTHROPIC_API_KEY` (the agent)
- `OPENAI_API_KEY` (the judge)
- `CONFIDENT_API_KEY` (optional, for the Confident AI dashboard)

#### Run it (PowerShell)
```powershell
cd C:\Users\ASMITA\OneDrive\Documents\deepeval_testing
.\.venv\Scripts\Activate.ps1
python evals/test_TaskCompletion.py
```

First time only, after activating: `pip install -r requirements.txt`

Each run makes paid calls to both Anthropic and OpenAI.
![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)

#### Reading the result
- Score 0.7 or higher: pass
- Score below 0.7: fail; read the `reason` to see why
- The agent should say the order is **Shipped** with ETA **2026-05-13**
- The score can vary slightly between runs because the judge is an LLM

#### Common problems
| Problem | Fix |
|---|---|
| `ModuleNotFoundError` | Activate `.venv`, then install the requirements |
| `Activate.ps1` is blocked | Run `Set-ExecutionPolicy -Scope Process RemoteSigned`, then activate again |
| API key or authentication error | Check the keys in `.env` |
| MCP server / connection error at startup | Activate `.venv` first; the agent starts `mcp_server.py` using `python` |
