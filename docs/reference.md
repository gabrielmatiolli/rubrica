# Reference

Tools, settings and tracing. Back to the [README](../README.md).

## Tools

The server speaks MCP over streamable HTTP at http://localhost:5092/mcp. `GET /health` answers `{"status": "ok"}`.

| Tool | What it does | Asks for approval |
| --- | --- | --- |
| `simulate_installments` | installments for a credit, term, fee and reserve fund | no |
| `search_rules` | articles that answer a question, from [Inciso](https://github.com/gabrielmatiolli/inciso) | no |
| `get_proposal` | reads a registered proposal | no |
| `register_proposal` | writes a proposal | **yes** |

### Arguments

| Argument | Used by | Accepted values |
| --- | --- | --- |
| `credit` | simulate, register | above 0, up to 10,000,000 (reais) |
| `months` | simulate, register | 1 to 300 |
| `adminFeePercent` | simulate, register | 0 to 100, total for the whole plan |
| `reserveFundPercent` | simulate, register | 0 to 100, total for the whole plan; 0 if left out |
| `customerName` | register | 2 to 100 characters |
| `question` | search | 3 to 1,000 characters |
| `id` | get | number of the proposal |

The ranges for credit and months are limits of this simulator, not of the law.

### Calculation

```
total       = credit + credit × fee + credit × reserve fund
installment = total ÷ months
```

R$ 80,000 over 60 months with a 15% fee gives a total of R$ 92,000 and installments of R$ 1,533.33. The last one is R$ 1,533.53, so that they add up to the total.

## Settings

### Agent (environment variables)

| Variable | Default | What it changes |
| --- | --- | --- |
| `MCP_URL` | `http://localhost:5092/mcp` | MCP server address |
| `OLLAMA_URL` | `http://localhost:11434` | Ollama address |
| `OLLAMA_MODEL` | `qwen2.5:7b` | local model; it must support tool calls |
| `LANGFUSE_BASE_URL` | `http://localhost:3000` | Langfuse address |
| `TRACING` | `1` | `0` turns tracing off |

The agent also reads `langfuse/.env`, if it exists.

### Server (`server/src/ConsorcioMcp/appsettings.json` or environment variables)

| Setting | Default | What it changes |
| --- | --- | --- |
| `RagUrl` | `http://localhost:8000` | Inciso address |
| `ProposalsDb` | `proposals.db` | SQLite file |
| `AllowedHosts` | `localhost;127.0.0.1` | host names the server answers to |

## Tracing

Optional. This starts Langfuse at http://localhost:3000, with random secrets and a local login written to `langfuse/.env`, which git ignores:

```bash
cd langfuse
python init_env.py
docker compose up -d     # give Docker about 6 GB of memory
```

The agent sends traces once that file exists. In Langfuse the project is still called `consorcio-agent`, the old name of this repository, so that existing local traces stay in the same place.

## Common problems

**The agent says the rule search is down.** Inciso isn't running on port 8000. Simulations and proposals still work.

**The agent fails as soon as it starts.** The MCP server isn't running at `MCP_URL`. Start it before the agent.

**The first rule search is slow.** Inciso is loading its models. The server waits up to 120 seconds.

**Answers take long.** On a 4 GB GPU, part of the model runs on the CPU. A scenario of the evaluation takes about 32 s on average.
