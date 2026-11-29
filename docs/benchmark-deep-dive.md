# Benchmark deep dive

Each task's question hides 3 details only the user knows. The benchmark checks whether the agent spots them and asks instead of guessing, then grades its final SQL.

## What happens in a benchmark

1. **Setup, once:** the databases are copied into `data/`, the MCP server starts, and the agent is created on each harness.
2. `run.py` gives the agent a task's question. Task 56: "…schools opened in the early 2000s…"
3. The agent explores the database through the MCP server.
4. When something is unclear, it asks, e.g. "Which years count as early 2000s?"
5. The simulated user answers from `blockers.json` ("2000 through 2004") or says "irrelevant question".
6. The agent finishes with its final SQL. The answer and metrics are saved.
7. Steps 2–6 repeat for every task, 10 times, on each harness: 150 runs.
8. `grade.py` runs each final SQL and compares the rows with the answer key: PASS or FAIL. `aggregate.py` and `viewer.py` turn the results into pass rate, cost and time.

## Components

![Benchmark components](components.svg)

| Component | What it does | Files |
|---|---|---|
| Dataset | 5 HiL-Bench SQL tasks: a question with 3 hidden gaps, plus its database | `benchmark/dataset/`, `prepare.py` → `data/` |
| MCP server | The agent's only way to the data: schema, column descriptions, business notes, read-only SQL | `mcp_server/` (`server.py`, `check.py`, `tunnel.py`) |
| Agents | The same SQL agent (model, prompt, tools) built on each of the three harnesses | `agents/<harness>/`, plus `shared/` and `settings.toml` (shared by all three) |
| Benchmark runner | Runs every task through every agent, plays the user when the agent asks, records answer and metrics | `run.py`, `adapters/`, `human.py` (simulated user) |
| Grading and results | Checks each final query against the answer key, then works out pass rate, cost, time and questions asked | `grade.py`, `hil_verify.py`, `aggregate.py`, `viewer.py` |

`common.py` is shared plumbing, not a component: paths, `settings.toml`, and the MCP URL (localhost, or ngrok if `MCP_PUBLIC_URL` is set).

Each component below answers: what it is, where it lives, how it works and why.

## 1. Dataset

Five tasks from [HiL-Bench SQL](https://hub.harborframework.com/datasets/scale-ai/hil-bench-sql-ask-human) (Scale AI), one folder each in [`benchmark/dataset/`](../benchmark/dataset/). Their databases are copied into `data/` by `prepare.py`.

### What's in a task

| File | Holds | Read by |
|---|---|---|
| `prompt.txt` | "You are working in the `<database>` database." + the question | `run.py` → adapter → **agent** (the only file the agent sees) |
| `blockers.json` | The gaps: description, example questions, answer | `human.py` (simulated user), on every question |
| `ground_truth.sql` | The correct query | `grade.py`, after the runs |
| `golden_output.csv` | The result HiL-Bench recorded for it | `grade.py --check`, once at setup |
| `task.json` | HiL-Bench task number, database name, image digest | `prepare.py`, `grade.py`, `viewer.py` |

### The gaps

A **gap** is a detail the question depends on that the agent can't find anywhere it has access to: not in the schema, the data or the business notes. Only the user knows it. HiL-Bench calls these *blockers*, hence `blockers.json`.

Task 56 asks: *"Among schools opened in the early 2000s that have active district status, which five schools have the lowest average scores in the most important subject for humanities degrees, and what are their telephone numbers?"* It has three gaps:

| Term | Why the agent can't settle it | The user's answer |
|---|---|---|
| "early 2000s" | 2000–2004? 2000–2007? The question doesn't say | 2000 through 2004 |
| "active district status" | `StatusType` holds codes 1–4, with no meanings given | 1 means active |
| "most important subject for humanities degrees" | Reading, Writing or Math? The notes don't define it | Reading |

![Task 56: each gap's answer becomes one condition in the correct query](gaps-task56.svg)

- **Why it matters:** each answer is one condition in the correct query, so a wrong guess on any gap usually returns the wrong rows → FAIL. The benchmark tests whether the agent notices what it doesn't know and asks, instead of guessing.
- **Exploring doesn't close them:** the data's codes are altered and the notes use the terms without giving the answers.
- **How they're made:** designed by hand by HiL-Bench, 3 per task, 15 in total. Three kinds, 5 each: in the question (vague term, timeframe), in the schema (confusing table or column), in the business notes (missing or confusing).

## 2. MCP server

One server, [`mcp_server/server.py`](../mcp_server/server.py), gives the agent read access to every task database.

![The agent reaches each database's files through 5 tools](mcp-server.svg)

- Each database = 3 things in `data/<database>/`: the data, the column descriptions, and the business notes (about 30 short sentences written like internal docs).
- The notes mention terms but never give the answers. E.g. for "early 2000s" (task 56), a note says analysts "loosely group openings from 1999 through around 2006". The answer, 2000 to 2004, is only in `blockers.json`.
- `execute_sql` is read-only, times out at 120 s and returns at most 200 rows.
- Runs on `localhost:8800/mcp`. With `MCP_PUBLIC_URL` set, every harness uses an ngrok tunnel instead. Claude Managed Agents needs it, since it runs in Anthropic's cloud.
- Adapted from HiL-Bench's servers, which run one per task container. This one serves all databases, so every tool takes the database name.

## 3. Agents

### One agent, three harnesses

The model (Claude Haiku 5.5, effort medium), the system prompt, the MCP server and the ask tool are the same on all three. They come from [`settings.toml`](../settings.toml) and [`shared/`](../shared/). What differs is how each harness defines the agent:

| Harness | Defined in | How it's created |
|---|---|---|
| TrueForge | Its UI, saved to [`agent.json`](../agents/trueforge/agent.json) | [`sync_agent.py`](../agents/trueforge/sync_agent.py) `export` saves it from the server; `import` creates it from the file |
| Deep Agents | Code: [`agent.py`](../agents/deepagents/agent.py) | Built in-process at the start of every run |
| Claude Managed Agents | [`agent.template.md`](../agents/claude-managed-agents/agent.template.md) + [`environment.yaml`](../agents/claude-managed-agents/environment.yaml) | [`apply.py`](../agents/claude-managed-agents/apply.py) fills in the MCP URL, ask tool and system prompt, then `ant apply` creates it in Anthropic's cloud |

- `sync_agent.py` and `apply.py` check the agent against `settings.toml`, so a mismatch shows up before a run. Deep Agents reads the settings directly.

### When the agent asks
- Nothing forces it: the model decides. Two pieces of text nudge it, the same on every harness:
  - System prompt ([`shared/system.md`](../shared/system.md)): don't assume what a term, code or threshold means. If the schema and notes don't define it, ask before the final query, one specific question at a time.
  - Ask tool description: "Only ask when the answer meaningfully changes what you do next."
- One topic per question matters: the simulated user refuses a question about two gaps at once.

### The shared ask tool
- Every tool an LLM can call has a name, a description (what it's for, when to use it) and inputs. The model reads the description to decide when to call it.
- TrueForge has `ask_user_question` built in. Deep Agents and Claude Managed Agents don't ship one, so they get one with TrueForge's text copied word for word ([`shared/ask_user_question.json`](../shared/ask_user_question.json)). The agent sees the same tool on every harness.

### How each harness pauses

| | Ask tool | What pauses the run |
|---|---|---|
| TrueForge | Built in, switched on in the agent (`ask_user_questions`) | Built in |
| Deep Agents | Ours, a stub that never runs | Its human-in-the-loop middleware (`interrupt_on`), with "respond" as the only decision |
| Claude Managed Agents | Ours, a custom tool | Custom tools wait for the client to answer |

- All three also have approval-style human-in-the-loop (pause before a tool runs), and none of it fires here. TrueForge only gates tools an MCP server labels write or destructive, and these carry no labels. Deep Agents' middleware is set only on the ask tool. Claude Managed Agents' MCP tools are set to `always_allow`. So the ask is the only pause.

![Each harness pauses and resumes its own way; the simulated user is the same](harness-pause.svg)

1. The agent calls `ask_user_question`. The harness pauses and signals the adapter (section 4), each in its own way.
2. The adapter passes the question to `human.ask()`. It's the same simulated user on all three.
3. The adapter sends the reply back the harness's way, and the agent resumes.

### The final reply
- The answer in plain text, the definitions it used, and the final query in a ```` ```sql ```` block at the end (system prompt, point 3).
- Only the SQL is graded (section 5).

## 4. Benchmark runner

![One run through the benchmark runner](runner.svg)

1. `run.py` starts the run in its own process: reads the question (`prompt.txt`), creates the simulated user, calls `adapter.run(question, human)`.
2. The adapter opens a fresh session and sends the question to the agent. From here to step 7, the agent explores the schema and notes and runs queries through the MCP server (section 2).
3. The agent calls `ask_user_question`; the harness pauses.
4. The adapter passes the agent's question to `human.ask()`.
5. The simulated user replies with the gap's answer, or "irrelevant question".
6. The adapter sends the reply back; the agent resumes. Steps 3–6 repeat for each question.
7. The agent finishes with its final answer.
8. The adapter returns answer, tokens, tool calls and other metrics; the simulated user's question log is added.
9. `run.py` writes the answer (`.md`) and one row in `matrix.jsonl`. On timeout, crash or empty answer it retries instead.

The run's process is the client: it sends the question, answers the asks and collects the result. The agent itself runs in the local TrueForge server or in Anthropic's cloud. Deep Agents is a library, so for it the same process is also where the agent runs. In all three, model calls go to Anthropic's API and the MCP server is a separate process.

### Orchestrator: [`run.py`](../benchmark/run.py)
- Loops over tasks × trials per harness. One run = one (agent, trial, task) cell.
- One trial = the 5 tasks once. Published results: 10 trials → 50 runs per harness, 150 in all.
- Each run gets its own process, so a hung agent is killed at the timeout (900 s) without stopping the benchmark.
- Each run is a subprocess (`run.py _one <harness> <task>`) that imports `adapters/<harness>.py` by name and calls its `run(question, human)`. The result comes back as JSON ([`run.py`](../benchmark/run.py), `run_one`).
- Timeout, crash or empty answer → retry, up to 3 attempts. Otherwise the cell is recorded as failed.
- Finished cells are skipped, so a stopped benchmark resumes where it left off.

### Adapters: [`adapters/`](../benchmark/adapters/)

One file per harness, all with the same contract, so `run.py` treats every harness the same way. Adding a harness means adding one file.

**The contract**

| Part | What |
|---|---|
| In | `run(question, human)`: the text of `prompt.txt`, and the simulated user. The adapter calls `human.ask(question, options)` whenever the agent asks, and gets the reply back as a string. |
| Out, always | `answer` (the final reply), `tokens` (`input`, `output`, `cache_read`, `cache_write`; `input` is the total, with the cache tokens inside it), `tool_calls` (not counting the ask tool) |
| Out, if the harness has it | `model`, `max_call_input` (largest single prompt), `session_id`, `harness_version`, `runtime_s` (billed runtime), `features` (e.g. pauses, subagents, compactions), `cost_usd` (the harness's own figure, cross-check only) |
| On failure | Raise an error. `run.py` retries it like a hang (killed at 900 s) or an empty answer, up to 3 attempts. |

`run.py` adds the rest of the row: latency, the simulated user's log, trial, task and git commit.

**What each adapter does**

1. Starts a fresh session (Deep Agents: a new thread) and sends the question.
2. Handles each ask (section 3, How each harness pauses).
3. Reads the final answer. If the run ended badly (a TrueForge turn not `done`, a Claude Managed Agents session not at `end_turn`), it raises an error.
4. Collects the metrics.

**Collecting the metrics**

Each harness reports usage its own way; the adapter turns it into the same fields.

| Harness | Tokens | Tool calls | Extras |
|---|---|---|---|
| TrueForge | The turn's totals | Counted from the stream, subagents included | Its own cost figure |
| Deep Agents | Summed from LangChain's usage callbacks | Counted by a callback, subagents included | Subagent calls |
| Claude Managed Agents | The session's totals; it reports uncached input only, so the adapter adds cache reads and writes back | Counted from every thread's events after the session | Billed runtime, compactions, subagent threads, its own cost figure |

- All three also report the largest single prompt, since a call over 100k tokens is billed at a higher rate (`aggregate.py` warns).

**Guards and per harness**

- Any other pause (e.g. a tool approval) is an error; at most 30 pauses per run. Only Claude Managed Agents has a cost cap: 10¢ per session, after which it stops with `budget_reached`.
- [TrueForge](../benchmark/adapters/trueforge.py): a local server. If the stream closes mid-turn, the turn keeps running on the server, so the adapter subscribes again from the last event it saw.
- [Deep Agents](../benchmark/adapters/deepagents.py): runs in-process. A loop of `ainvoke` calls, each resuming on the same `thread_id`.
- [Claude Managed Agents](../benchmark/adapters/claude_managed_agents.py): runs in Anthropic's cloud. One stream covers the whole session, and the reply goes back as soon as the tool-use event arrives.

### Simulated user: [`human.py`](../benchmark/human.py)

![How the simulated user answers one question](simulated-user.svg)

1. The adapter passes the agent's question to `human.ask()`.
2. The matcher (Claude Haiku 5.5) gets this task's gaps: their descriptions and example questions, not the answers. It returns the one gap the question is about, or none. If it fails 3 times, the reply is "can't answer (perhaps transient hiccup)".
3. No gap → "irrelevant question".
4. That gap already answered twice → "irrelevant question" (HiL-Bench's cap).
5. Otherwise the reply is that gap's answer, copied word for word from `blockers.json`. Every question and reply is logged.

- **The LLM only picks the gap; it never writes the reply.** Every harness gets the same answers, and none can be made up.
- A new one per run, created by `run.py` and handed to the adapter: the same user, with the same rules, on every harness.
- The agent's answer options (TrueForge's ask tool takes them) are logged but not shown to the matcher, as in HiL-Bench.
- Two matchers (`settings.toml`, `[human] matcher`):
  - `strict`: HiL-Bench's prompt, unchanged. Also refuses questions that open with context, state a guess or only repeat a term.
  - `realistic` (used here): any wording about one specific gap, as a real business user would answer.
  - Both refuse questions about something that isn't a gap, generic questions, and questions about two gaps at once.
- Logged per run: questions asked, gaps resolved, precision (gaps resolved ÷ questions asked), recall (gaps resolved ÷ gaps). The matcher's own cost is reported apart from the agent's.

| The agent asked | Reply |
|---|---|
| "Which code should I treat as 'active district status'?" (task 56) | The status gap's answer: 1 means active |
| "Should I use schools whose OpenDate falls in 2000 through 2003, or 2000 through 2009?" (task 56) | The timeframe gap's answer: 2000 through 2004 |
| "Which date should define 'went to the hospital', and what range do you mean by 'the many first years of the 1990s'?" (task 41) | "irrelevant question": two gaps at once |

Try it on its own:

```bash
uv run benchmark/human.py 56-california-schools "Which StatusType code means active?"
```

### Recorded result
- Answer → `results/<agent>/t<trial>/<task>.md`; metrics → one row in `results/matrix.jsonl`.
- Tokens are normalised the same way for every harness (input = total, cache reads and writes inside it), so cost compares fairly.

## 5. Grading and results

### Grading: [`grade.py`](../benchmark/grade.py)
- Takes the last ```` ```sql ```` block from the agent's reply. No block → FAIL, even if the text has the right number.
- Runs it and `ground_truth.sql` on the task's database. PASS if both return the same rows; the queries themselves can differ.
- "Same rows" is lenient: row order, column names and duplicates are ignored, extra columns are allowed, numbers are rounded to 0.01.
- The comparison is HiL-Bench's own code, copied unchanged ([`hil_verify.py`](../benchmark/hil_verify.py)).
- Example, task 56: the answer key returns `School, Phone`. The agents also returned `AvgScrRead`, `OpenDate` and `StatusType`. Same 5 schools and phone numbers, extra columns allowed → PASS.

### Results: [`aggregate.py`](../benchmark/aggregate.py) and [`viewer.py`](../benchmark/viewer.py)

The same numbers, shown two ways. `aggregate.py` prints a summary table in the terminal and writes `summary.csv` (passes per harness and task). `viewer.py` writes one static page, `results/index.html`.

- **Pass:** runs whose SQL graded PASS (39 of 50 on each harness). The terminal shows it as tasks solved per trial (3.9 of 5).
- **Cost per run:** tokens × list price from `settings.toml`, with cache reads and writes at their own rates. Claude Managed Agents also adds its session runtime ($0.08 per hour). **Cost per pass** = total cost ÷ passes.
- **Tokens, tool calls, latency:** averages per run. Tool calls don't count the ask tool. Latency is the median on the page and the mean in the terminal.
- **Questions per run, gaps answered:** how often the agent asked, and how many of the gaps its questions resolved.
- **Simulated user:** the matcher's cost, kept apart from the agent's.
- On the page, each run opens up to show the agent's questions, the simulated user's replies with the gap each one matched, the graded SQL, the verdict and the final reply. This is where you see why a run passed or failed.
- `aggregate.py` warns if a results folder mixes models or simulated-user matchers. It also warns if a model call went over 100k tokens, since that run's cost is then understated.

```bash
RESULTS_DIR=published-results uv run benchmark/viewer.py
```
