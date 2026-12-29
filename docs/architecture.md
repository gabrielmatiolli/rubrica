# Architecture

How Rubrica works and why. Back to the [README](../README.md).

## The programs

```
rubrica (Python)  --MCP over HTTP-->  ConsorcioMcp (C#)  --HTTP-->  Inciso (rule search)
   |        |                               |
 Ollama   Langfuse (optional)            SQLite (proposals)
```

- **Agent** (`agent/`): talks to the person, runs the model and decides what may run. It has no business rules of its own.
- **MCP server** (`server/`): owns the tools, the calculation and the data. Any MCP client can use it, but the approval step belongs to the agent: another client has to ask on its own.
- **[Inciso](https://github.com/gabrielmatiolli/inciso)**: a separate project that searches the official texts.

The server keeps the name `ConsorcioMcp` because it describes the domain of its tools, not the agent.

## The graph

```mermaid
flowchart TD
    S([message]) --> model
    model -->|tool calls| check
    model -->|answer| review
    model -->|over 6 tool rounds| give_up
    check -->|only reads, or blocked| tools
    check -->|at least one write| approval
    approval --> tools
    tools -->|person said no| refused
    tools -->|otherwise| model
    review -->|fine, or replaced| E([end])
    review -->|no tool was used| check
    review -->|try again| model
    refused --> E
    give_up --> E
```

| Step | What it does | File |
| --- | --- | --- |
| `model` | the local model answers or picks tools | `graph.py` |
| `check` | compares the arguments with what the person wrote | `grounding.py` |
| `approval` | stops on a LangGraph `interrupt` and waits for the decision | `graph.py` |
| `tools` | runs what was allowed; blocked calls get an error the model can read | `graph.py` |
| `refused` | a fixed message after a "no" | `graph.py` |
| `review` | compares cited articles with what the searches returned | `citations.py` |
| `give_up` | ends the turn after 6 rounds of tools | `graph.py` |

## The checks

### Approval by default

A tool skips approval only when the server declares `readOnlyHint: true`. Anything else asks, including a tool added later with no annotation. In the terminal, only `s` approves; pressing Enter refuses.

### No invented data

A small model fills a missing argument with a plausible value, such as "João Silva" or 12%, instead of asking. `grounding.py` looks for each name, credit, term and fee in what the person wrote, and understands forms like *80 mil*, *1,5 milhão* and *5 anos*. If something is missing, the call is blocked and the model is told to ask. Some amounts written in words, such as *meio milhão*, can't be compared and pass.

### No invented law

`review` looks at the final answer:

1. It cites only articles that a search returned: it goes out.
2. It states a rule and no tool was called in this turn: the answer is discarded and the code runs the search with the person's question.
3. Otherwise, it is discarded and the model gets one more try, told what was wrong.
4. If it insists, a fixed answer replaces it, saying that no rule was found to confirm it.

### Refusals

After a "no", the code answers with the reason the person gave. The model used to make up a legal one.

### The server

`register_proposal` validates its input and recalculates the installment, so a wrong number from the model is never stored. Money is stored as text to keep it exact, and the last installment absorbs the rounding of cents.

`search_rules` returns at most 3 passages and drops those that score more than 2 points below the best one, because the small model mixes in whatever else it is given.

## Where things are

```
server/
  src/ConsorcioMcp/
    ConsorcioTools.cs   the four tools
    Simulator.cs        installment calculation and its limits
    ProposalStore.cs    SQLite
    RulesClient.cs      client for the Inciso search
  tests/                simulator and server tests
agent/
  src/rubrica/
    graph.py            the graph
    grounding.py        compares tool arguments with what the person wrote
    citations.py        compares cited articles with what the searches returned
    scoring.py          evaluation rules
    runtime.py          MCP connection, model and tracing
    cli.py              terminal chat with approval
    config.py           settings
  eval/                 scenarios, runner and saved results
  tests/
langfuse/               local Langfuse, trimmed from the official compose file
```
