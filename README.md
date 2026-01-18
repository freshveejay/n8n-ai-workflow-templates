# n8n AI Workflow Templates

Production-ready n8n workflows for AI automation with OpenAI, LangChain, and custom integrations.

## Workflows Included

### 1. AI Customer Support Bot
- Webhook trigger → OpenAI → Slack/Email response
- Automatic ticket classification
- Sentiment analysis

### 2. Document Processing Pipeline
- File upload → OCR → GPT summarization → Database storage

### 3. Content Generation Workflow
- Schedule trigger → Research → Generate → Review → Publish

### 4. RAG Query Endpoint
- HTTP endpoint for vector search + LLM responses

### 5. MCP Tool Integration
- Connect external MCP servers as n8n tools

## Quick Start

1. Import workflows into n8n
2. Configure credentials (OpenAI, database, etc.)
3. Activate workflows

## Workflow Architecture

```
┌─────────┐     ┌─────────┐     ┌─────────┐
│ Trigger │────▶│   AI    │────▶│ Action  │
│ (HTTP)  │     │ (GPT-4) │     │ (Slack) │
└─────────┘     └─────────┘     └─────────┘
```

## Key Patterns

### Error Handling
All workflows include retry logic and error notifications.

### Credential Management
Sensitive data stored in n8n credentials, not workflow JSON.

### Modular Design
Workflows use sub-workflows for reusable components.

## Requirements

- n8n v1.0+
- OpenAI API key
- (Optional) Pinecone, Slack, database credentials

## License

MIT
