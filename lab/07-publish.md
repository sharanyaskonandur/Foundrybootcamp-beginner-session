# Step 7 (optional follow-up) – Publish: Teams, Microsoft 365 Copilot and Copilot Studio (15 min)

**Outside the 45-minute session.** Start with the tested core agent still available (or recreate it after cleanup), and confirm publishing permissions beforehand. Model router and company grounding are not required.

You built and tested the agent in the Playground. Now put it **where people already work**.

| Where | How | Status |
|---|---|---|
| **Microsoft Teams + Microsoft 365 Copilot** | Foundry portal → **Publish** | GA |
| **Copilot Studio** (as a connected agent) | Copilot Studio → add your Foundry agent | Preview |
| **Your own apps / other agents** | The agent's **Responses** and **A2A** endpoints | Available / preview |

## 7a. Publish to Teams and Microsoft 365 Copilot

**Before you start:** you need the **Foundry User** role on the project (step 0), and the project must allow public network access.

| # | Click / do | Choose / type |
|---|---|---|
| 1 | Open **Shopping-Assistant** → click **Publish** (top right) | – |
| 2 | Choose **Teams and Microsoft Copilot** | The publish dialog opens |
| 3 | **Name** | `Shopping-Assistant` |
| 4 | **Publish version** | `1.0.0` |
| 5 | **Short description** | `Helps Contoso shoppers find products and store policies.` |
| 6 | **Description** | `Answers questions about Contoso products, prices, delivery and returns.` |
| 7 | **Developer** | Your name |
| 8 | **Next: Publish options** → **Direct publish** tab | – |
| 9 | *Choose who can use this agent* | **Just you** |
| 10 | Click **Publish** | ✅ **Publish successful** |

> 💡 **Just you** = available right away, no admin approval. **People in your organization** = your Microsoft 365 admin approves it first (Microsoft 365 admin center → Requests), then it shows under **Built by your org**.

**Foundry does this for you:** builds the Teams app package, submits it to the Copilot and Teams agent catalogs, and turns on the **Activity protocol** with the right authorisation.

### Test in Teams

1. Open **Microsoft Teams** (or Microsoft 365 Copilot) → agent store → **Your agents** → **Shopping-Assistant**.
2. Type:

```
Show me black running shoes under 120 euro.
```

👀 Same answer as in the Playground (Swift Runner €99, Night Dash €115).

## 7b. Add it to Copilot Studio as a connected agent (preview)

Copilot Studio can hand tasks to your Foundry agent. It talks to it over the **Activity protocol** – publishing in 7a already switched that on.

First, in Foundry, copy two values:

| # | Click / do | Copy |
|---|---|---|
| 1 | Project **Overview** page | The **project endpoint** – `https://<account>.services.ai.azure.com/api/projects/<project>` |
| 2 | Agent **Details** tab | The **Agent ID** (the agent name: `Shopping-Assistant`) |

Then in Copilot Studio:

| # | Click / do | Choose / type |
|---|---|---|
| 1 | Open https://copilotstudio.microsoft.com → open (or create) a **primary agent** | – |
| 2 | **Build** tab → **Connected agents** → **Add** → **Add Foundry agent** | – |
| 3 | **Create new connection** | Authentication: **Microsoft Entra ID User Login** · Project endpoint from above |
| 4 | **Next** → **Name** | `Contoso shopping assistant` |
| 5 | **Description** | `Use for questions about Contoso Sports products, prices, stock, delivery and returns.` |
| 6 | **Agent ID** | `Shopping-Assistant` |
| 7 | **Add to agent** → test in the Copilot Studio test pane | – |

⌨️ Type in the Copilot Studio test pane:

```
Which Contoso running shoes are black and under 120 euro?
```

👀 Copilot Studio routes the question to your Foundry agent and shows its answer.

> ⚠️ Error *"endpoint does not support activity"* (400)? The Activity protocol is not on yet – do 7a first. Only agents built in the **new** Foundry portal can be connected.

## 7c. See all the ways in (2 min)

| # | Click / do | What you see |
|---|---|---|
| 1 | Agent → **Details** tab → **Endpoints** | **Responses** endpoint (for your own apps) and **A2A** endpoint (for other agents) |
| 2 | **Channels** section | **Teams & Microsoft Copilot** – now published |

✅ **Checkpoint:** Shopping-Assistant answers in Teams **and** from Copilot Studio – same agent, same toolbox.

📖 Docs: [Publish to Microsoft Copilot and Teams](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/publish-copilot) · [Add a Foundry agent in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-agent-foundry)

➡️ Next: [Step 8 – Clean up](08-cleanup.md)
