# Foundrybootcamp-beginner-session
### Lab 01 · Build it (basic) – your first AI agent in Microsoft Foundry (no code)

Part of the **Microsoft Foundry Winter Bootcamp** (MicroHack). Everything happens in the browser – no code, no SDK.

| | |
|---|---|
| **Level** | Beginner |
| **Time** | 45 minutes follow-along; any theory introduction is separate |
| **You need** | The **username and password** from the MicroHack – everything else is already provisioned |
| **You will build** | `Shopping-Assistant` – a prompt agent with one toolbox of five tools |

## Already set up for you (MicroHack)

You get a **username and password**; you don't have to set anything up. Your account has **Owner** rights and comes with:

| Ready | Name |
|---|---|
| Foundry project | `bootcamp` |
| Chat model | `bootcamp-chat` (gpt-5.4-mini) |
| Embedding model | `bootcamp-embedding` |
| Azure AI Search, pre-indexed with 100,000 synthetic IT support tickets | index `bootcamp-baseline-v1` · connection `bootcamp-search` |
| Tracing to Application Insights | connection `bootcamp-tracing` |

**Do not delete anything** – the environment is shared by all six bootcamp labs.

## What you will build

**Assignment:** *Shopping-Assistant helps Contoso Sports shoppers with products, policies, live information and totals – and helps store staff solve IT problems using past support tickets and Microsoft Learn.*

```
 Shopper / store staff ──► Shopping-Assistant (prompt agent · bootcamp-chat, then model-router)
                               │  instructions: which tool to use when
                               ▼
                 contoso-store-toolbox  (one MCP endpoint)
                    ├─ File search ──► products.md + store-policies.md
                    ├─ Foundry IQ ──► AI Search index bootcamp-baseline-v1 (IT tickets)
                    ├─ Web search ──► live / general info, with sources
                    ├─ Code interpreter ──► totals and comparisons
                    └─ MCP: Microsoft Learn ──► official docs (existing MCP server)
                               ▼
   In the portal (look only) ──► versions · Responses / A2A endpoints · Publish options (Teams, M365 Copilot, Copilot Studio)
```

## How each step is written

Every step tells you exactly:
- 🖱️ **what to click** (in a table, in order)
- ⌨️ **what to type in chat** (in a grey box – copy and paste it)
- 👀 **what you should see**

## Lab steps

| Step | What you do | Time | Guide |
|---|---|---|---|
| 0 | Sign in – your environment is ready-made | 5 min | [lab/00-your-lab-environment.md](lab/00-your-lab-environment.md) |
| 1 | Create your first agent | 5 min | [lab/01-create-your-first-agent.md](lab/01-create-your-first-agent.md) |
| 2 | Build the **toolbox** (File search, Foundry IQ, Web search, Code interpreter, Microsoft Learn **MCP**) | 12 min | [lab/02-build-the-toolbox.md](lab/02-build-the-toolbox.md) |
| 3 | Test each tool and read the **trace** | 8 min | [lab/03-test-tools-and-traces.md](lab/03-test-tools-and-traces.md) |
| 4 | Let Foundry pick the model with **model router** | 7 min | [lab/04-model-router.md](lab/04-model-router.md) |
| 5 | See where your agent can go: versions, endpoints and **Publish** options (look only) | 6 min | [lab/05-publish-options.md](lab/05-publish-options.md) |
| 6 | Wrap up (nothing to delete) | 2 min | [lab/06-wrap-up.md](lab/06-wrap-up.md) |

**Total: 45 minutes.** The environment must be provisioned before the session. Trainers should confirm tool access, model-router availability and tracing beforehand. Keep to each step's time box; if deployment is delayed, watch the trainer's prepared example rather than extending the session.

## Files you will use

| File | Used in | Purpose |
|---|---|---|
| [assets/agent-instructions.txt](assets/agent-instructions.txt) | Step 1 | Instructions, including which tool to use when |
| [assets/products.md](assets/products.md) | Step 2 (File search) | Sample product catalog (fictional) |
| [assets/store-policies.md](assets/store-policies.md) | Step 2 (File search) | Sample returns & delivery policy (fictional) |
| [assets/test-prompts.md](assets/test-prompts.md) | Steps 3–4 | Prompts to try, with expected answers |

## Key ideas (in one line each)

- **Agent** = model + instructions + tools.
- **Instructions** tell the agent who it is, what rules to follow and which tool to use when.
- **Toolbox** is one set of tools for an assignment, behind one MCP endpoint, reusable by any agent.
- **MCP** (Model Context Protocol) is the standard way to plug existing tools into agents.
- **Foundry IQ** grounds an agent on an Azure AI Search knowledge source.
- **Traces** show what the agent actually did (which tool, what it found).
- **Model router** picks the best model for each question (Balanced, Quality or Cost).
- **Publish** puts the same agent in Teams, Microsoft 365 Copilot and Copilot Studio (in your own tenant – not in this bootcamp).

## Learn more

- Foundry Agent Service overview – https://learn.microsoft.com/en-us/azure/ai-foundry/agents/overview
- What is Toolbox? – https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/toolbox-overview
- Connect to MCP servers – https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/model-context-protocol
- File search tool – https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/file-search
- Deploy and configure model router – https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-configure
- Publish to Microsoft Copilot and Teams – https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/publish-copilot
- Add a Foundry agent in Copilot Studio – https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-agent-foundry

> Product and policy data in this repo is fictional and for training only. The IT support tickets dataset is *Synthetic IT Support Tickets* by Muhammad Ahsan (CC BY 4.0), provisioned by the bootcamp organisers.
> The Foundry portal changes often – if a button name differs slightly, look for the closest match.
