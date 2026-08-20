---
name: ai-integration
description: Integrate AI capabilities into an existing application with robust provider abstraction, validation, safety, and observability.
---

# AI Integration

Design AI features around the application's actual requirements.

Consider:
- provider abstraction
- prompt/version management
- structured outputs
- schema validation
- retries
- rate limits
- token/cost controls
- streaming
- error handling
- privacy
- logging without sensitive data
- evaluation

Never hardcode API keys.

Use environment variables and server-side secret handling where required.

Do not assume model capabilities; verify against the project's provider/API.
