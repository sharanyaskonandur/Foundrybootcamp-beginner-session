# Step 8 – Clean up and recap (3 min)

**Session clock: 42–45 minutes.** Start cleanup now; resource deletion may finish after the session.

To stop costs from lab resources after the session:

| You used… | Click / do |
|---|---|
| A **new resource group used only for this lab** | Azure portal → **Resource groups** → `rg-foundry-lab-<initials>` → **Delete resource group** → type the name → **Delete** |
| A **shared project** | Delete only your lab-owned `Shopping-Assistant` agent, uploaded files and `contoso-store-toolbox` toolbox. Delete a model deployment only if you created it solely for this lab and nobody else uses it; ask the trainer if unsure. Never delete shared resources. |
| **Optional follow-up resources**, if you created them | Also remove your published Teams app (Teams → Apps → Manage your apps), Copilot Studio connected agent and lab-only `model-router` deployment. Do not delete shared company data or connections. |

Optional follow-ups need the agent and toolbox. If you choose to keep your own lab resources for later, understand that costs may continue and arrange a cleanup time; otherwise recreate them when you resume.

## 🎉 What you built today

- A ready Foundry project with a model deployment (pre-work)
- A prompt agent with clear instructions
- A **Toolbox** for the agent's assignment: File search, Web search, Code interpreter and an existing **MCP** server
- A look at **traces** to see which tool ran

**Optional follow-up outcomes (not part of the 45-minute session):**

- Smart model choice with **model router**
- Grounding on **Foundry IQ** or **SharePoint**
- The agent **published** to Teams / Microsoft 365 Copilot and connected in **Copilot Studio**
