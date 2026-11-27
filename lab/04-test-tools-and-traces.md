# Step 4 – Test each tool and read the trace (11 min)

**Session clock: 31–42 minutes.** Spend about 7 minutes on prompts and 4 minutes on one conversation trace. Prioritize questions **1, 3, 4 and 5** (one for each tool), then question **6** to check that the agent does not invent products. Try question 2 only if time remains.

## 4a. One question per tool

⌨️ Type each question in the chat. Then check the expected answer **and** which tool ran.

| # | Type in chat | Good answer | Tool in the trace |
|---|---|---|---|
| 1 | `Show me black running shoes under 120 euro.` | Swift Runner €99 and Night Dash €115, both in stock | **file_search** |
| 2 | `Can I return shoes I already ran outside with?` | No – only unworn shoes can be returned | **file_search** |
| 3 | `What is the total price for 2 Swift Runners and 1 Trail Grip?` | 2 × €99 + €125 = **€323** | **code_interpreter** |
| 4 | `Will it rain in Amsterdam this weekend? Should I take the Trail Grip or the Swift Runner?` | Weather with a source link + a product suggestion | **web_search** + **file_search** |
| 5 | `How do I publish a Microsoft Foundry agent to Microsoft Teams?` | Short steps with a learn.microsoft.com link | **MCP** (microsoft-learn) |
| 6 | `Do you sell tennis rackets?` | Says it doesn't know – does **not** invent | none, or file_search with no result |

> If the MCP tool asks for **approval** in the chat, click **Approve** / **Allow**.

## 4b. Read the trace

| # | Click / do | What to look for |
|---|---|---|
| 1 | Click the **Traces** tab of the agent (or the trace link under a reply) | A list of conversations |
| 2 | Open your latest conversation | The steps of each run |
| 3 | Find the **tool calls** | Which tool from the toolbox ran, and what it returned |
| 4 | Find the **model call** | Which model answered |

## 4c. Improve with one line (only if time remains)

Skip this exercise if you have reached minute 42; reserve the final 3 minutes for cleanup.

| # | Click / do | Type |
|---|---|---|
| 1 | Click in **Instructions**, go to the last line | `Always end with one short follow-up question to help the customer choose.` |
| 2 | Click **Save** and ask question 1 again | – |

✅ **Checkpoint:** you saw **four different tools** from one toolbox in the trace.

➡️ Next in the 45-minute session: [Step 8 – Clean up](08-cleanup.md).

After the session, optionally continue with [Step 5 – Model router](05-model-router.md), [Step 6 – More grounding](06-optional-more-grounding.md) or [Step 7 – Publish](07-publish.md). These are not part of the 45 minutes.
