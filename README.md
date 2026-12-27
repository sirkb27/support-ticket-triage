# Support Ticket Triage

An n8n workflow that classifies a support ticket and drafts a reply using Google Gemini. It runs on n8n Community Edition.

## How it works

```mermaid
flowchart LR
    A[Webhook] --> B[Classify ticket]
    B --> C[Draft reply]
    C --> D[Return JSON]
```

Tickets are classified as `billing`, `bug`, `how-to` or `other`. Drafts are returned to the caller and are not sent to customers.

## Requirements

- Docker
- A Gemini API key from [Google AI Studio](https://aistudio.google.com)

## Setup

1. Start n8n:

   ```bash
   docker run -d --name n8n --restart unless-stopped \
     -p 127.0.0.1:5678:5678 \
     -v n8n_data:/home/node/.n8n \
     docker.n8n.io/n8nio/n8n:2.50.20
   ```

2. Open http://localhost:5678 and create the owner account.
3. Create a new workflow and import `workflow.json` from the **⋯** menu.
4. Open the Gemini model node, add your API key as a credential and select a model (built with `gemini-3.5-flash-lite`).
5. Publish the workflow.

## Try it

```bash
curl -X POST http://localhost:5678/webhook/ticket \
  -H "Content-Type: application/json" \
  -d '{"message":"I was charged twice this month"}'
```

Example response (the draft wording will vary):

```json
{
  "category": "Billing",
  "draft": "Thanks for letting us know. We'll look into the duplicate charge and follow up with you."
}
```

## Limitations

- A person should review every draft before using it.
- Ticket text goes straight into the prompts, so a malicious ticket could steer the output (prompt injection).
- The webhook has no authentication. Keep it on localhost.
- The free Gemini tier has rate limits, and Google may use its prompts and responses to improve products. Use test data only.

## Roadmap

- [ ] Human approval before a reply is sent
- [ ] Answers grounded in help documents
- [ ] A set of test tickets to measure classification accuracy
