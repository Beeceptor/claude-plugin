# Beeceptor for Claude

Create mock APIs, simulate failures, and inspect webhook traffic with Beeceptor.

Build a test version of an API from sample JSON or API documentation. Configure mock rules for success, error, and latency scenarios, and inspect requests received by your Beeceptor endpoint. Available operations depend on your account permissions and endpoint plan.

## Connect your account

This plugin bundles the Beeceptor MCP connector (`https://mcp.beeceptor.com/mcp`). After installing, choose **Connect**, sign in to the Beeceptor account you intend to use, and approve access. Ask "Which Beeceptor account am I using?" to check the connected profile before changing an endpoint.

Prefer manual setup? In Claude's connector settings, add a custom connector with the same URL, or in Claude Code run:

```
claude mcp add --transport http beeceptor https://mcp.beeceptor.com/mcp
```

## Try a mock request

> Create a new free Beeceptor endpoint. Configure GET /inventory to return HTTP 200 with the JSON body {"available":true}. Give me the URL and a curl command to verify it.

Send the GET request to the returned URL. Expect HTTP 200 and the JSON body you specified. To test a failure, ask Claude to add a separate GET /limited rule that returns HTTP 429.

## What's included

| Component | Purpose |
|---|---|
| `mock-api` skill | Build mock APIs, persistent CRUD resources, and stateful test flows |
| `inspect-webhooks` skill | Catch-all receivers and request inspection |

## What Claude can do

Claude can read the connected account profile, list accessible endpoints, inspect rules and settings, and retrieve captured request data when the plan permits. It can also create endpoints, add or reorder mock rules, update settings and state, or delete rules and request history. Specify the endpoint name when asking Claude to change an existing service.

[Website](https://beeceptor.com/) · [Support](https://app.beeceptor.com/contact) · [Privacy policy](https://beeceptor.com/pages/privacy/)
