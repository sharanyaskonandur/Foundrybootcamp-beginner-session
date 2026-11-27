# Step 3 – Build the toolbox for your agent's assignment (18 min)

**Session clock: 13–31 minutes.** Keep all four tools below; model router, company grounding and publishing are outside this session. If an upload or connection blocks progress, ask the trainer for help rather than starting an optional topic.

## Your agent's assignment

> **Shopping-Assistant** helps Contoso Sports shoppers find products, explains store policies, checks live information, calculates totals – and helps store staff with quick Microsoft how-to questions.

Instead of adding tools one by one to the agent, you put **all the tools for this assignment in one Toolbox**. The agent connects to the toolbox through **one MCP endpoint**.

| Part of the assignment | Tool in the toolbox | Grounded on |
|---|---|---|
| Products, prices, stock, delivery, returns | **File search** | `assets/products.md`, `assets/store-policies.md` |
| Live / general info (weather, running tips) | **Web search** | The public web (with sources) |
| Totals and comparisons | **Code interpreter** | – (it runs Python) |
| Microsoft how-to questions | **MCP server** – *Microsoft Learn* (existing, no sign-in) | Official Microsoft Learn docs |

> ⚠️ Toolbox is in **preview** and the portal screens change often. If a button name is slightly different, pick the closest match.
> ℹ️ Web search added through a toolbox uses **Grounding with Bing Search** (added directly to an agent it uses **Web IQ**). Both can send data outside the Azure compliance boundary – fine for this lab with fictional data.

## 3a. Create the toolbox

| # | Click / do | Choose / type |
|---|---|---|
| 1 | Left menu: **Build → Tools** → **Toolboxes** tab | – |
| 2 | Click **+ Create toolbox** | – |
| 3 | **Name** | `contoso-store-toolbox` |
| 4 | **Description** | `Tools for the Contoso Sports shopping assistant` |

## 3b. Add the four tools

| # | Click / do | Choose / type |
|---|---|---|
| 1 | **+ Add tool → File search** → **Upload files** | `assets/products.md` and `assets/store-policies.md` – wait until both show **Ready** |
| 2 | Tool description | `Contoso product catalog and store policies (prices, stock, delivery, returns)` |
| 3 | **+ Add tool → Web search** | Description: `Live or general information that is not in the Contoso files` |
| 4 | **+ Add tool → Code interpreter** | Description: `Maths, totals and price comparisons` |
| 5 | **+ Add tool → MCP** → browse the **catalog** and pick **Microsoft Learn** – or choose **Custom → MCP** | Name: `microsoft-learn` · Endpoint: `https://learn.microsoft.com/api/mcp` · Authentication: **Unauthenticated** |
| 6 | Click **Create** / **Save** | – |

✅ The toolbox shows **version 1** with **4 tools**.

> 💡 Can't upload files inside the toolbox in your region? Add **File search** directly to the agent instead (**Agent → Tools → + Add → File search**) and keep the other three tools in the toolbox.

## 3c. Attach the toolbox to your agent

| # | Click / do | Choose / type |
|---|---|---|
| 1 | **Build → Agents** → open **Shopping-Assistant** | – |
| 2 | **Tools → + Add → Toolbox** | `contoso-store-toolbox` |
| 3 | **Instructions** box: select all and replace | Paste the new [assets/agent-instructions.txt](../assets/agent-instructions.txt) (it tells the agent **which tool to use when**) |
| 4 | Click **Save** | – |

✅ **Checkpoint:** the agent shows one toolbox with File search, Web search, Code interpreter and Microsoft Learn MCP.

📖 Docs: [What is Toolbox?](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/toolbox-overview) · [Connect to MCP servers](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/model-context-protocol)

➡️ Next: [Step 4 – Test each tool and read the trace](04-test-tools-and-traces.md)
