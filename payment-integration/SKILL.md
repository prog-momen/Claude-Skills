---
name: payment-integration
description: Implement payment and subscription flows with secure server-side verification and webhook handling.
---

# Payment Integration

Treat payment systems as security-sensitive.

Never trust client-side payment status.

Design around:
- server-side verification
- provider webhooks
- idempotency
- payment states
- retries
- refunds
- subscriptions
- failed payments
- signature verification
- audit logs
- secret management

Never expose provider secret keys.

Use the official provider SDK/API and current project conventions.

Do not store raw card data.
