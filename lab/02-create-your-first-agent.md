# Step 2 – Create your first agent (8 min)

**Session clock: 5–13 minutes.** Use the project and model you prepared in Steps 0–1.

## 2a. Create the agent

| # | Click / do | Type |
|---|---|---|
| 1 | Go to your project **Home** page | – |
| 2 | Click **Create an agent** (or **Build → Agents → + New agent**) | – |
| 3 | **Agent name** box | `Shopping-Assistant` |
| 4 | Click **Create** | – |

✅ The agent **Playground** opens: settings on the left, chat on the right.

## 2b. Set the model and instructions

| # | Click / do | Type / paste |
|---|---|---|
| 1 | **Model** dropdown → pick your deployment from Step 1 | – |
| 2 | Open [`assets/agent-instructions.txt`](../assets/agent-instructions.txt) in this repo → **copy all** | – |
| 3 | Click in the **Instructions** box → paste | *(the whole text)* |
| 4 | Click **Save** | – |

## 2c. Chat with it

⌨️ **Type in the chat box** and press Enter:

```
Hi! What can you help me with?
```

👀 Expected: it introduces itself as the shopping assistant for **Contoso Sports**.

⌨️ **Type in chat:**

```
Do you have black running shoes under 120 euro?
```

👀 Expected: it says it **doesn't have the product information yet** (it must not invent products). We fix this in Step 3 by giving it a toolbox.

💡 Optional: switch the chat pane from **Chat** to **YAML** to see the whole agent as text.

✅ **Checkpoint:** the agent answers and follows its instructions.

➡️ Next: [Step 3 – Build the toolbox](03-build-the-toolbox.md)
