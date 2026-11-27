# Step 6 (optional follow-up) – Ground on your own company data: Foundry IQ or SharePoint (10 min)

**Outside the 45-minute session.** Start with the core agent and toolbox still available (or recreate them after cleanup). Model router is not required.

File search is great for a few files. For **real company knowledge** you have two more options. Do this step only if your trainer has set up the prerequisites.

| | **Foundry IQ** (knowledge base) | **SharePoint** tool (preview) |
|---|---|---|
| Grounds on | An Azure AI Search index / knowledge base (many sources) | A SharePoint site or folder |
| Needs | An **Azure AI Search** resource connected to the project | A **Microsoft 365 Copilot licence** (or pay-as-you-go), same tenant, READ access to the site |
| Permissions | Index / knowledge base access | The **user's own** SharePoint permissions (on-behalf-of) |
| In a toolbox? | ✅ Yes | ❌ No – add it **directly to the agent** |
| Works after publishing to Teams? | ✅ | ❌ Not when published to Teams |

## 6a. Option A – Foundry IQ

| # | Click / do | Choose / type |
|---|---|---|
| 1 | **Build → Tools → Toolboxes** → open `contoso-store-toolbox` | – |
| 2 | **+ Add tool → Foundry IQ** (Azure AI Search) | Pick the knowledge base / index your trainer shared |
| 3 | Description | `Contoso company knowledge (policies, FAQs)` |
| 4 | **Save** → a new toolbox version is created → set it as **default** | Your agent picks it up automatically |

## 6b. Option B – SharePoint

| # | Click / do | Choose / type |
|---|---|---|
| 1 | **Build → Agents → Shopping-Assistant → Tools → + Add → SharePoint** | – |
| 2 | **+ New connection** → site or folder URL | `https://<company>.sharepoint.com/sites/<site>` (not the full browser address) |
| 3 | **Save** the connection and the agent | – |

## 6c. Type in chat

```
What is our returns policy for worn shoes? Show the source document.
```

👀 Expected: an answer with a **citation** to the knowledge base or SharePoint document.

✅ **Checkpoint:** the answer cites your own company content.

📖 Docs: [SharePoint tool](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/sharepoint) · [What is Toolbox? (supported tools)](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/toolbox-overview)

➡️ Next: [Step 7 – Publish](07-publish.md)
