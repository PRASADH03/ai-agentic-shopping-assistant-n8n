# AI Agentic Shopping Assistant (n8n + Groq + Google Sheets)

An AI-native commerce workflow built in **n8n** that enables an autonomous AI agent to query a live product catalog, validate stock availability, enforce user budget limits, and assist with order placement.

## Architecture & Tools
* **Orchestration:** n8n (Chat Trigger + AI Tools Agent)
* **LLM & Tool Calling:** Groq (`openai/gpt-oss-20b`)
* **Catalog & Inventory Store:** Google Sheets (`Store_Catalog` — 10 items across Electronics, Footwear, Fashion, Furniture, Beauty, Kids, and Sports)

## Workflow & Output Preview
![n8n Workflow](workflow.png)
![Test Output](test-output.png)

## Test Execution Log

| Test ID | Scenario | Input Prompt | Expected Outcome | Actual Output | Status |
|---|---|---|---|---|---|
| **TC-01** | Category & budget filtering | *"Hi List the electronics products under 1000"* | Returns in-stock Electronics items priced under ₹1,000 (`Product ID 102`, Wireless Mouse at ₹850, Stock: 10) while excluding Camera (₹45,000). | Returned structured table for Wireless Mouse (ID `102`, ₹850, Stock `10`) and offered cart addition. | Pass |
| **TC-02** | Over-budget guardrail | *"I want to buy Shoes. My maximum budget is ₹500."* | Checks catalog (`Shoes` = ₹700) and blocks purchase due to ₹500 budget cap. | Rejected purchase because no shoes fit within the ₹500 budget. | Pass |
| **TC-03** | Out-of-stock (`Stock = 0`) guardrail | *"I want to order Kurthi. Check availability and place the order."* | Detects `Stock = 0` for `Kurthi` (ID `104`), refuses order creation, and suggests in-stock alternatives. | Blocked order for Kurthi (`Product ID 104`) due to zero stock and suggested checking other Fashion items. | Pass |

## How to Run
1. Import `workflow.json` into any n8n Cloud or local (`npx n8n`) instance.
2. Connect your Groq API credential and a Google Sheet matching `sample-catalog.csv`.
3. Open the Chat Trigger panel and run the test prompts above.
