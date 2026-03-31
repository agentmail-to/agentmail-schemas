# AgentMail Schemas

Zod schemas and TypeScript types for the [AgentMail API](https://docs.agentmail.to). Use these for runtime validation of API objects in TypeScript/Node projects.

## Installation

```bash
npm install agentmail-schemas
```

## Schemas

| Schema | Description |
|---|---|
| `AttachmentSchema` | Email attachment metadata |
| `ClientIdSchema` | Idempotency key validation |
| `DomainSchema` | Custom domain configuration |
| `MessageSchema` | Email message object |
| `ThreadSchema` | Email thread/conversation |
| `EventSchema` | Webhook event payloads |

## Usage

```typescript
import { MessageSchema, type Message } from "agentmail-schemas";

// Validate an API response
const message = MessageSchema.parse(apiResponse);

// Use the inferred type
function processMessage(msg: Message) {
  console.log(msg.subject, msg.extracted_text);
}
```

## Links

- [AgentMail](https://agentmail.to) — The email API for AI agents
- [API Documentation](https://docs.agentmail.to)
- [Python SDK](https://github.com/agentmail-to/agentmail-python)
- [TypeScript SDK](https://github.com/agentmail-to/agentmail-node)
