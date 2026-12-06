---
name: inspect-webhooks
description: Set up a Beeceptor catch-all endpoint to receive webhooks, and inspect captured requests (headers, payloads, matched rules). Use when the user needs to debug a webhook or callback, see what a client is actually sending, find why a request didn't match a rule, or needs a throwaway URL to receive HTTP events.
---

# Receive and inspect webhooks

1. **Get a receiver.** Use an existing endpoint if the user names one; otherwise create a new one. Its default behavior is enough to capture any path and method. Give the user the URL to register with the sending service.
2. **Wait for traffic, then read it.** Retrieve captured requests (availability depends on the account plan). Filter by path, method, or time window when the user is looking for something specific.
3. **Report what matters**: method, path, key headers (signature, content type, user agent), and the payload. Point out likely problems: missing signature headers, wrong content type, malformed JSON, unexpected retries.
4. **For unmatched or wrongly matched requests**, compare the captured request against the rule list and explain which rule matched (or why none did), then offer a fix.
5. **Treat payloads as sensitive.** Summarize rather than dump tokens or personal data. Only delete request history when the user asks.
