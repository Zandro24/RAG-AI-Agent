# RAG AI Agent — Zandro Portfolio Chatbot

An n8n chat workflow for the Zandro Pante portfolio website. It retrieves portfolio information from a Google Doc and uses an AI agent to answer visitor questions about services, projects, skills, tools, pricing, and work process.

## How it works

1. **When chat message received** accepts a visitor's message. The workflow limits the message passed to the agent to 500 characters.
2. **Get a document** retrieves the configured Google Doc as the knowledge source for that chat turn.
3. **AI Agent** combines the visitor's message, the retrieved document, and optional portfolio context provided in chat metadata. It uses a short memory window of four messages.
4. **Groq Chat Model** and **OpenRouter Chat Model** are attached to the agent, with fallback enabled. Configure valid credentials for the models you want available.
5. The agent is instructed to answer in the visitor's latest language, stay within Zandro's portfolio and services, avoid unsupported claims, and keep replies to three short sentences. It can share the Calendly booking link when relevant.

## Requirements

- An n8n instance with the Chat Trigger feature available.
- A Google account and a Google Doc containing current portfolio information.
- Credentials for Groq and OpenRouter, or at least the model provider(s) you intend to use.
- A website or chat interface to connect to the n8n chat trigger if you want visitors to use it.

## Import and configure

1. In n8n, choose **Workflows → Import from File** and select `RAG AI Agent.json`.
2. Open **Get a document** and select your Google Docs credential. Make sure the credential can read the document. The imported node points to the document configured when this workflow was exported; replace it with your own portfolio knowledge document if needed.
3. Open **Groq Chat Model** and **OpenRouter Chat Model**, select the corresponding credentials, and confirm the model IDs are available to your accounts. The agent has fallback enabled, so check both provider connections and their fallback behavior in your n8n version.
4. Review the **AI Agent** system message. Update the portfolio name, services, response rules, and booking URL to match your current information. Keep facts and prices in the Google Doc current; the agent is instructed to use that source and not make up missing details.
5. Save the workflow. Use the **When chat message received** node's test/chat option to try sample questions and inspect the n8n execution if something fails.
6. Activate the workflow and connect the Chat Trigger's production chat URL to your website or chat interface. Follow the instructions for the chat integration you use; the workflow export does not include a website widget.

## Chat behavior and customization

The current prompt configures the assistant to:

- Answer only questions about Zandro and his work.
- Reply in the language and style of the visitor's latest message, including Tagalog, Taglish, or Ilocano.
- Use only the portfolio context and Google Doc knowledge supplied to it, and say when it does not have enough information.
- Keep answers friendly, plain text, and no more than three short sentences.
- Share `https://calendly.com/kzpante123/new-meeting` as plain text when booking is relevant.

Edit the **AI Agent** system message to change these rules. The workflow also reads `metadata.portfolioContext` from the chat event when present, so a website integration can pass relevant portfolio context there.

## Privacy and deployment notes

- Treat the Chat Trigger as visitor-facing when exposed on a public website. Review your n8n access, usage limits, and any rate limiting or abuse protection appropriate for your deployment.
- Do not put API keys or passwords in the prompt, workflow code, or this repository. Store provider credentials in n8n's credential manager.
- Avoid placing private or sensitive information in the Google Doc or chat metadata. Only include information you intend the assistant to use in responses.
- Review answers and test common questions before sharing the chat URL publicly. Model output can still be incorrect even when grounded in a document.

## Troubleshooting

- **Google Docs error:** Check that the Google credential is selected and has access to the configured document.
- **Model error:** Check Groq/OpenRouter credentials, model availability, and provider limits. Review each model node's execution details.
- **Answers lack current details:** Update the Google Doc and confirm **Get a document** is reading the intended document.
- **Chat does not start:** Test the Chat Trigger in n8n, then confirm the production workflow is active and the website is using the current production chat URL.
- **Unexpected answers:** Inspect the execution input and retrieved document content, then adjust the **AI Agent** instructions and knowledge source.

## Files

- `RAG AI Agent.json` — n8n workflow export.
- `RAG AI Agent.png` — workflow image.
