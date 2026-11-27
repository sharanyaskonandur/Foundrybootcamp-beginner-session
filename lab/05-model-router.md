# Step 5 (optional follow-up) – Let Foundry pick the model: model router (10 min)

**Outside the 45-minute session.** The core lab uses `gpt-4.1-mini`; it does not require model router. Continue only if you kept your lab resources, or recreate the core agent and toolbox after cleanup.

## What is it? (1 minute)

**Model router** is one deployment that picks the best model for **each** question:

- easy question → small, fast, cheap model
- hard question (reasoning, maths, tools) → bigger model
- you can see which model answered in the trace

| Routing mode | What it does |
|---|---|
| **Balanced** (default) | Cheapest model that is almost as good as the best one |
| **Quality** | Always the best model, ignores cost |
| **Cost** | Cheapest model within a wider quality range |

> You do **not** need to deploy the underlying models yourself (except Claude models).
> Model router is only in some regions – check with your trainer.

## 5a. Deploy model router

| # | Click / do | Choose / type |
|---|---|---|
| 1 | Top-right navigation: click **Discover** | – |
| 2 | Left menu: click **Models** (model catalog) | – |
| 3 | Search box | `model-router` |
| 4 | Click **model-router** → click **Deploy** | – |
| 5 | Choose **Custom settings** | – |
| 6 | **Deployment name** | `model-router` *(never name it `auto`)* |
| 7 | **Routing mode** dropdown | **Balanced** |
| 8 | Leave **Route to a subset of models** off (full pool) | – |
| 9 | Click **Deploy** | – |

✅ The deployment appears under **Build → Models**.

> ℹ️ Want *Quality* or *Cost*? Pick it in step 7. To change the mode later you deploy again – changes can take up to 5 minutes.

## 5b. Use it in your agent

| # | Click / do | Choose |
|---|---|---|
| 1 | **Build → Agents** → open **Shopping-Assistant** | – |
| 2 | **Model** dropdown | `model-router` |
| 3 | Click **Save** | – |

## 5c. Type in chat and compare

⌨️ An **easy** question:

```
What colours does the Swift Runner come in?
```

⌨️ A **harder** question:

```
I run 3 times a week, half on muddy trails and half on the road in the dark. My budget is 250 euro for two pairs. Which two shoes should I buy and why? Show the total price.
```

👀 Expected: Trail Grip (€125) + Night Dash (€115) = **€240**, with a short reason for each.

## 5d. See which model answered

| # | Click / do | What to look for |
|---|---|---|
| 1 | Open the **Traces** tab → latest conversation | – |
| 2 | Click the **model call** of each question | The **model** name – often a different model for the easy and the hard question |

✅ **Checkpoint:** your agent runs on `model-router` and you saw which model answered.

📖 Docs: [Deploy and configure model router](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-configure)

➡️ Next: [Step 6 – More grounding (optional)](06-optional-more-grounding.md) · or go straight to [Step 7 – Publish](07-publish.md)
