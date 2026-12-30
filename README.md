# n8n AI Automation Workflows

A curated collection of 3 modular **n8n** workflow templates built for AI-powered customer support, voice handling, and calendar scheduling. All exported JSON files contain **no hardcoded API keys or credentials** — connect your own OAuth/API credentials inside n8n after import.

## Included Workflows

| Folder | File | Nodes | Integrations | Description |
|---|---|---|---|---|
| `01-voice-agent/` | `AI_Voice_Agent.json` | 19 | OpenAI, Webhook, Gmail, Google Calendar | Webhook-driven AI voice assistant that processes inbound requests, checks/books calendar slots, sends Gmail confirmations, and returns structured webhook responses. |
| `02-chatbot/` | `AI_Chatbot.json` | 8 | OpenAI, Chat Trigger, Window Buffer Memory, Google Calendar, Google Sheets, Sub-workflow Tool | Conversational AI agent with short-term memory, sheet logging, calendar tool integration, and modular sub-workflow invocation. |
| `03-calendar-checker/` | `Calendar_Checker.json` | 5 | Execute Workflow Trigger, Google Calendar, Code Node | Reusable sub-workflow that checks Google Calendar availability and returns clean, structured open time slots to parent agents. |

## How to Import & Run

1. Open your **n8n** instance.
2. Go to **Workflows → Add Workflow → Import from File** and select any `.json` file above.
3. Attach your own credentials in n8n:
   - `openAiApi` (OpenAI API Key)
   - `googleCalendarOAuth2Api` (Google Calendar OAuth2)
   - `gmailOAuth2` (Gmail OAuth2 — required for `01-voice-agent`)
   - `googleSheetsOAuth2Api` (Google Sheets OAuth2 — required for `02-chatbot`)
4. Import `03-calendar-checker/Calendar_Checker.json` first if you want `02-chatbot/AI_Chatbot.json` to call it as a sub-workflow tool.
5. Test with a sample payload and activate when ready.

## Security Note
No API keys, OAuth tokens, or personal customer data are stored in these workflow files.
