# Microsoft Foundry – Beginner Hands-on Lab
### Build your first AI agent (no code)

Part of the **Microsoft Foundry series** – Session 1 (Beginner).

In this lab you build a simple **retail shopping assistant** agent in the Microsoft Foundry portal.
Everything is done in the browser – no code, no SDK, no backend to deploy.

| | |
|---|---|
| **Level** | Beginner |
| **Time** | ~60 minutes |
| **You need** | An Azure subscription and access to a Microsoft Foundry project |
| **You will build** | `Shopping-Assistant` – a prompt agent grounded on a small product catalog |

## What you will build

```
 Customer question ──► Shopping-Assistant (prompt agent)
                          │  model: gpt-4.1-mini (or similar)
                          │  instructions: retail rules
                          ▼
                     File search tool ──► products.md + store-policies.md
```

## Lab steps

| Step | What you do | Guide |
|---|---|---|
| 0 | Check prerequisites | [lab/00-prerequisites.md](lab/00-prerequisites.md) |
| 1 | Set up your Foundry project and deploy a model | [lab/01-setup-project-and-model.md](lab/01-setup-project-and-model.md) |
| 2 | Create your first agent | [lab/02-create-your-first-agent.md](lab/02-create-your-first-agent.md) |
| 3 | Add knowledge with File search | [lab/03-add-knowledge-file-search.md](lab/03-add-knowledge-file-search.md) |
| 4 | Test the agent and look at the trace | [lab/04-test-and-view-traces.md](lab/04-test-and-view-traces.md) |
| 5 | Clean up | [lab/05-cleanup.md](lab/05-cleanup.md) |

## Files you will use

| File | Used in | Purpose |
|---|---|---|
| [assets/agent-instructions.txt](assets/agent-instructions.txt) | Step 2 | Copy–paste instructions for the agent |
| [assets/products.md](assets/products.md) | Step 3 | Sample product catalog (fictional) |
| [assets/store-policies.md](assets/store-policies.md) | Step 3 | Sample returns & delivery policy (fictional) |
| [assets/test-prompts.md](assets/test-prompts.md) | Step 4 | Prompts to try |

## Key ideas (in one line each)

- **Agent** = model + instructions + tools.
- **Instructions** tell the agent who it is and what rules to follow.
- **Tools** let the agent do things or look things up (here: *File search*).
- **Playground** is where you chat with and change your agent.
- **Traces** show what the agent actually did (which tool, what it found).

## Learn more

- Foundry Agent Service overview – https://learn.microsoft.com/en-us/azure/ai-foundry/agents/overview
- File search tool – https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/file-search

> All product and policy data in this repo is fictional and for training only.
> The Foundry portal changes often – if a button name differs slightly, look for the closest match.

# Foundrybootcamp-beginner-session
