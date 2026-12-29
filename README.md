# Rubrica

An agent that simulates Brazilian consortium plans (*consórcio*), looks up the rules, and registers a proposal only after a person approves it.

A *rubrica* is the set of initials you put on each page of a contract to show you have seen it. The name is the idea of the project: the agent prepares the work, and nothing is written without yours.

The tools live in an MCP server written in C#/.NET. The agent is a LangGraph graph in Python running a local model (qwen2.5:7b through Ollama), traced with a self-hosted Langfuse. Proposals are fictitious: registering one writes a row to a local SQLite file.

![A terminal chat: the agent asks to register a proposal with a 15% fee, the person refuses because the fee is high, asks again with 12%, approves, and the agent confirms the registration](docs/demo.gif)

*A real conversation with the local model, redrawn as a terminal. Its waiting time is cut: the whole conversation took 70 s on a 4 GB GPU.*

> This repository used to be called `consorcio-agent`.

## What it does

A 7B model makes things up, so the code checks what it can instead of relying on the prompt:

- **Approval by default.** A tool runs without asking only if the server declares it read-only. A new tool with no annotation asks.
- **No invented data.** If the model fills in a name, credit, term or fee the person never gave, the call is blocked before anyone is asked to approve it.
- **No invented law.** An answer that states a rule with no search behind it is discarded, and the code runs the search itself.
- **Refusals answered by code.** After a "no", the model used to invent a legal reason for it. It no longer writes that message.
- **The server doesn't trust the agent.** It validates the input and recalculates the installment.

These checks have gaps, listed under [Limits](#limits).

## Results

42 scenarios run against the real server and model, scored by rules:

| Scenarios | v0: prompt only | v3: all checks |
| --- | --- | --- |
| First 28 | 17 | 28 |
| All 42 | not run | 40 |

By the end the scenarios were known, so 40 of 42 is an optimistic number. The table by version and set, and the failures it hides, are in [docs/evaluation.md](docs/evaluation.md).

## Quick start

You need the .NET 10 SDK, Python 3.11+, [Ollama](https://ollama.com), and Docker for the rule search and the optional tracing.

```bash
git clone https://github.com/gabrielmatiolli/rubrica.git
cd rubrica
ollama pull qwen2.5:7b
```

Then, each in its own terminal:

**1. Rule search.** Follow the quick start of [Inciso](https://github.com/gabrielmatiolli/inciso) up to `inciso ingest`, then in that repository run:

```bash
uvicorn inciso.api:app --port 8000
```

Without it, `search_rules` returns an error and the other tools work.

**2. MCP server**, at http://localhost:5092/mcp:

```bash
cd server
dotnet run --project src/ConsorcioMcp
```

**3. Agent:**

```bash
cd agent
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
rubrica
```

Things to try, in Portuguese:

- *Quanto fica a parcela de um consórcio de R$ 80.000 em 60 meses, com taxa de administração de 15%?*
- *Posso usar o FGTS para dar lance?*
- *Registre uma proposta para Ana Teste: 80 mil reais, 60 meses, taxa de 15%.*

## How it works

```mermaid
flowchart LR
    P[Person] --> M[Model]
    M -->|wants a tool| C[Check arguments]
    C -->|reads| T[Tools]
    C -->|writes| A{Person approves?}
    A -->|yes| T
    A -->|no| X[Fixed refusal message]
    T --> M
    M -->|answers| R[Review citations]
    R --> O[Answer]
```

The full graph, the four tools and the reasons behind each check are in [docs/architecture.md](docs/architecture.md).

## Documentation

| Document | What it covers |
| --- | --- |
| [Architecture](docs/architecture.md) | The two programs, the graph step by step and what each check does |
| [Reference](docs/reference.md) | Tools and their arguments, settings, tracing and common problems |
| [Evaluation](docs/evaluation.md) | Scenarios, results by version and known failures |

## Tests

They need no model, database or network services:

```bash
cd server && dotnet test     # 15 tests
cd agent && pytest           # 47 tests
```

## Limits

- The citation check compares article numbers. It doesn't know whether the sentence says what the article says, nor which of the two texts the number belongs to.
- Rules stated without a search are detected by common phrasings (*"não pode exceder"*, *"é vedado"*). Other wordings go through.
- The server has no authentication and accepts only localhost. Don't expose it.
- The simulation is a simplification: credit, administration fee and reserve fund spread evenly, with no insurance or yearly adjustment. This is information, not financial or legal advice.

## Stack

C# · .NET 10 · MCP · Python · LangGraph · Ollama · Langfuse · SQLite · Docker
