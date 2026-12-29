### for checking the various test cases

| # | Test file | What it shows | Type |
|---|---|---|---|
| 1 | `evals/test_TaskCompletion.py` | Task Completion on the final answer | Black box |
| 2 | `evals/test_TracingComponentsTest.py` | Tracing with Task Completion + Tool Correctness | White box |

**Black box** = we only look at the question and the final answer.
**White box** = we also look inside, at the steps and tools the agent used.

#### Setup for all tests
`.env` in the project root needs:
- `ANTHROPIC_API_KEY` (the agent)
- `OPENAI_API_KEY` (the judge)
- `CONFIDENT_API_KEY` (optional, for the Confident AI dashboard)

Activate the virtual environment in each new PowerShell terminal:
```powershell
cd C:\Users\ASMITA\OneDrive\Documents\deepeval_testing
.\.venv\Scripts\Activate.ps1
```

First time only, after activating: `pip install -r requirements.txt`

Each run makes paid calls to both Anthropic and OpenAI.

---

## 1. Running the 1st golden test set showcasing the Task Completion metric (black box testing)
To certify an agent, we need any one or multiple of the metrics below:

![AI agent metrics in DeepEval](image.png)

| Metric | Question it answers |
|---|---|
| Task Completion | Did the agent do what the user asked? |
| Step Efficiency | Did it avoid unnecessary steps? |
| Argument Correctness | Did it pass the right inputs to the tools? |
| Tool Correctness | Did it call the right tools? |
| Plan Adherence | Did it follow its own plan? |
| Plan Quality | Was the plan a good one? |

File: `evals/test_TaskCompletion.py`

**Concept:** Task Completion checks whether the agent actually did what the user asked.
An LLM judge (GPT-4o) reads the question and the agent's answer, then gives a score from 0 to 1.

#### What the test does
1. Sends "Where is my order ORD-1042?" to `support_agent` (Claude) in `agent_instrumented.py`.
2. Puts the question and the agent's reply into an `LLMTestCase`.
3. Scores it with `TaskCompletionMetric(threshold=0.7, model="gpt-4o")`.

No `expected_output` is needed for this metric.

#### Run it (PowerShell)
```powershell
python evals/test_TaskCompletion.py
```

![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)

#### Reading the result
- Score 0.7 or higher: pass
- Score below 0.7: fail; read the `reason` to see why
- The agent should say the order is **Shipped** with ETA **2026-05-13**
- The score can vary slightly between runs because the judge is an LLM

P.S.: `LLMTestCase` and `evaluate` are used when we do black box testing.

---

## 2. Running 2 golden test sets showcasing tracing with Task Completion + Tool Correctness (white box testing)

File: `evals/test_TracingComponentsTest.py`

**Concept:** a correct answer is not enough. We also want to know that the agent got there the right way, by calling the right tool.

- **Span** = one step, such as an LLM call or a tool call
- **Trace** = all the spans for one question, together

### 2.1 How the steps get recorded: `CallbackHandler`

```python
from deepeval.integrations.langchain import CallbackHandler
```

`CallbackHandler` connects **LangChain** (which runs the agent) to **DeepEval** (which tests it). It works like a recorder, noting each step the agent takes.

For "Where is my order ORD-1042?" it records:
1. Claude reads the question and decides to use a tool.
2. The tool `get_order_status` runs and returns "Shipped".
3. Claude writes the final reply.

How `agent_instrumented.py` uses it:
```python
# 1. Import it
from deepeval.integrations.langchain import CallbackHandler

# 2. Create the recorder
deepeval_callback = CallbackHandler()

# 3. Attach it when the agent runs
agent.ainvoke(
    {"messages": [...]},
    config={"callbacks": [deepeval_callback]},
)
```

The import alone does nothing. Recording only happens because of step 3.

| Without `CallbackHandler` | With `CallbackHandler` |
|---|---|
| We only see the final answer | We also see which tools were called, their inputs and their outputs |
| Hard to tell why an answer is wrong | We can find the step that went wrong |

The test in section 1 does not strictly need it, because it passes the question and answer to the metric itself. Section 2 does need it, because Tool Correctness has to know which tools were called.

### 2.2 How the test works

For testing the traces or the internal components, the class `EvaluationDataset` needs to be instantiated, and then we loop over the object's `evals_iterator`.

| Piece | Job |
|---|---|
| `Golden` | One test question plus the tool we expect |
| `EvaluationDataset` | Holds all the goldens |
| `evals_iterator(metrics=[...])` | Gives one golden at a time and scores the trace it produces |
| `@observe(name="support_agent")` | Creates the outer span around our function |
| `get_current_golden()` | Gets the golden being tested right now |
| `update_current_trace(...)` | Copies the expected tools onto the trace so the metric can compare |

In short: `@observe` records our own Python function, and `CallbackHandler` records everything LangChain does inside it.

### 2.3 What we expect

| Golden question | Expected tool | Something is wrong if we get |
|---|---|---|
| Where is my order ORD-1042? | `get_order_status` | only `get_refund_policy` |
| What is refund policy for electronics? | `get_refund_policy` | only `get_order_status` |

So for the order question we should get `get_order_status`, and if we get `get_refund_policy` instead, this means there is something wrong.

**Please note:** `ToolCorrectnessMetric` as used here doesn't require an LLM as a judge. It only does an assertion-style comparison of the expected tools and the tools actually called.

| Metric | How it scores | Judge |
|---|---|---|
| Task Completion | Did the agent do the task? | GPT-4o |
| Tool Correctness | Do the tool names match? | None, rule-based |

### 2.4 Run it (PowerShell)
```powershell
python evals/test_TracingComponentsTest.py
```

**Result in the terminal:** both goldens passed both metrics. Average scores were 0.97 for Task Completion and 1.00 for Tool Correctness.

![Terminal result of the tracing test](image-1.png)

**Result in the Confident AI dashboard:** 2 of 2 test cases passing. The run took 24.7s and the evaluation cost was $0.0208.

![Confident AI dashboard for the test run](image-2.png)

### 2.5 DeepEval inspect UI
Also, there is a new thing: the `deepeval inspect` UI. It opens the traces of the last saved run in the terminal, without going to the dashboard.

```powershell
pip install "deepeval[inspect]"
deepeval inspect
```

![DeepEval inspect UI showing the trace tree](image-3.png)

How to read the tree in the screenshot:

| Span | Meaning | Recorded by |
|---|---|---|
| `support_agent` | Our outer function | `@observe` |
| `LangGraph` | The agent run | `CallbackHandler` |
| first `ChatAnthropic` | Claude decides which tool to use | `CallbackHandler` |
| `get_order_status` | The tool runs (12ms) | `CallbackHandler` |
| second `ChatAnthropic` | Claude writes the final reply | `CallbackHandler` |

Almost all of the 6.10s went on the two model steps (2.53s and 3.51s). The tool itself was very fast.

Keys: left/right arrows = previous/next trace, `/` = search, `q` = quit.

---

## Black box vs white box

| | 1. Black box | 2. White box |
|---|---|---|
| Looks at | Question and final answer | Every step and tool call |
| Uses | `LLMTestCase` + `evaluate` | `EvaluationDataset` + `evals_iterator` |
| Needs tracing? | No | Yes |
| Answers | Is the answer good? | Did the agent get there the right way? |

---

## Common problems
| Problem | Fix |
|---|---|
| `ModuleNotFoundError` | Activate `.venv`, then install the requirements |
| `Activate.ps1` is blocked | Run `Set-ExecutionPolicy -Scope Process RemoteSigned`, then activate again |
| API key or authentication error | Check the keys in `.env` |
| MCP server / connection error at startup | Activate `.venv` first; the agent starts `mcp_server.py` using `python` |
