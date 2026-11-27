# Foundrybootcamp-beginner-session
### Build your first AI agent (no code)

Part of the **Microsoft Foundry series** – Session 1 (Beginner).

In this lab you build a simple **retail shopping assistant** agent in the Microsoft Foundry portal.
Everything is done in the browser – no code, no SDK, no backend to deploy.

| | |
|---|---|
| **Level** | Beginner |
| **Time** | 45-minute session, with setup completed beforehand |
| **You need** | An Azure subscription, a ready Foundry project and a deployed chat model (Steps 0–1) |
| **You will build** | `Shopping-Assistant` – a prompt agent grounded on a small product catalog |

## What you will build

**Assignment:** *Shopping-Assistant helps Contoso Sports shoppers find products, explains store policies, checks live information, calculates totals – and helps store staff with Microsoft how-to questions.*

```
 Shopper / staff ──► Shopping-Assistant (prompt agent, model: gpt-4.1-mini)
                          │  instructions: which tool to use when
                          ▼
              contoso-store-toolbox  (one MCP endpoint)
                 ├─ File search ──► products.md + store-policies.md
                 ├─ Web search ──► live / general info, with sources
                 ├─ Code interpreter ──► totals and comparisons
                 └─ MCP: Microsoft Learn ──► official docs (existing MCP server)
```

**Optional follow-up, outside the 45 minutes:** model router, Foundry IQ / SharePoint grounding, and publishing to Teams / Microsoft 365 Copilot or connecting in Copilot Studio.

## How each step is written

Every step tells you exactly:
- 🖱️ **what to click** (in a table, in order)
- ⌨️ **what to type in chat** (in a grey box – copy and paste it)
- 👀 **what you should see**

## Before the session

Complete [Step 0 – Prerequisites](lab/00-prerequisites.md) and [Step 1 – Project and model](lab/01-setup-project-and-model.md) beforehand. Allow at least 15 minutes, plus any deployment or access-resolution time.

**Trainer checklist:** verify the chosen region supports the four toolbox tools, check participant permissions, and confirm model deployments and file uploads work before starting. If setup is incomplete, resolve it before the session rather than adding it to the 45-minute agenda.

## 45-minute agenda

| Elapsed time | Minutes | Activity | Guide |
|---|---|---|---|
| 0–5 | 5 | Introduce the shopping-assistant assignment and confirm everyone has a ready project/model | This README |
| 5–13 | 8 | Create the agent, paste instructions and try the first chat | [Step 2](lab/02-create-your-first-agent.md) |
| 13–31 | 18 | Build and attach the four-tool toolbox | [Step 3](lab/03-build-the-toolbox.md) |
| 31–42 | 11 | Try one prompt per tool, check grounding and inspect a trace | [Step 4](lab/04-test-tools-and-traces.md) |
| 42–45 | 3 | Recap and clean up lab-owned resources | [Step 8](lab/08-cleanup.md) |
| **Total** | **45** | **Setup and optional follow-ups are not included** | |

Finish the core path at **Step 4 → Step 8**. Do not deploy model router, connect company data or publish during this session.

## Lab guides

| Step | What you do | Guide |
|---|---|---|
| 0 | **Pre-work:** check prerequisites | [lab/00-prerequisites.md](lab/00-prerequisites.md) |
| 1 | **Pre-work:** set up your Foundry project and deploy a model | [lab/01-setup-project-and-model.md](lab/01-setup-project-and-model.md) |
| 2 | Create your first agent | [lab/02-create-your-first-agent.md](lab/02-create-your-first-agent.md) |
| 3 | Build the **toolbox** for the agent's assignment (File search, Web search, Code interpreter, Microsoft Learn **MCP**) | [lab/03-build-the-toolbox.md](lab/03-build-the-toolbox.md) |
| 4 | Test each tool and read the **trace** | [lab/04-test-tools-and-traces.md](lab/04-test-tools-and-traces.md) |
| 5 | **Optional follow-up:** let Foundry pick the model with **model router** | [lab/05-model-router.md](lab/05-model-router.md) |
| 6 | **Optional follow-up:** ground on company data with **Foundry IQ** or **SharePoint** | [lab/06-optional-more-grounding.md](lab/06-optional-more-grounding.md) |
| 7 | **Optional follow-up:** publish to Teams / Microsoft 365 Copilot and connect in **Copilot Studio** | [lab/07-publish.md](lab/07-publish.md) |
| 8 | Clean up | [lab/08-cleanup.md](lab/08-cleanup.md) |

## Files you will use

| File | Used in | Purpose |
|---|---|---|
| [assets/agent-instructions.txt](assets/agent-instructions.txt) | Steps 2 and 3 | Copy–paste instructions for the agent |
| [assets/products.md](assets/products.md) | Step 3 (File search) | Sample product catalog (fictional) |
| [assets/store-policies.md](assets/store-policies.md) | Step 3 (File search) | Sample returns & delivery policy (fictional) |
| [assets/test-prompts.md](assets/test-prompts.md) | Step 4; optional Step 5 | Core and follow-up prompts to try |

## Key ideas (in one line each)

- **Agent** = model + instructions + tools.
- **Instructions** tell the agent who it is and what rules to follow.
- **Tools** let the agent do things or look things up (File search, Web search, Code interpreter, MCP).
- **MCP** (Model Context Protocol) is the standard way to plug existing tools into agents.
- **Playground** is where you chat with and change your agent.
- **Model router** picks the best model for each question (Balanced, Quality or Cost).
- **Toolbox** is a reusable set of tools you manage once and share across agents.
- **Traces** show what the agent actually did (which tool, what it found).

## Learn more

- Foundry Agent Service overview – https://learn.microsoft.com/en-us/azure/ai-foundry/agents/overview
- File search tool – https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/file-search
- Deploy and configure model router – https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-configure
- What is Toolbox? – https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/toolbox-overview
- Connect to MCP servers – https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/model-context-protocol
- Publish to Microsoft Copilot and Teams – https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/publish-copilot
- Add a Foundry agent in Copilot Studio – https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-agent-foundry

> All product and policy data in this repo is fictional and for training only.
> The Foundry portal changes often – if a button name differs slightly, look for the closest match.
