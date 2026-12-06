---
name: mock-api
description: Build a working mock API or virtual service using Beeceptor from sample JSON, API docs, a PDF, a link, or a plain-language description. Use when someone wants to mock an API or third-party dependency, create a test endpoint, configure mock rules, simulate errors or latency, or build persistent CRUD resources and stateful API journeys.
---

# Mock an API on Beeceptor

Use the connected Beeceptor MCP tools to configure a service the user can call. Start with the behavior they need to test. A sample response and a route can be enough. Preserve requested field names, types, status codes, and fixed values. Ask for clarification when the choice changes the behavior a client would observe.

## Choose the endpoint

A Beeceptor endpoint is a named mock server with its own base URL, rules, settings, and state. One endpoint can serve many routes, such as `/orders` and `/payments`. A new route usually needs a rule on the same endpoint.

Confirm the account with `get_profile` and discover accessible endpoints with `endpoint_list`. Use the exact endpoint the user named. If they ask for a new service without naming an existing endpoint, use `endpoint_create_free`. If they mean an existing service and the target is unclear, ask which one. Use the returned mock URL and pass the endpoint name on every endpoint-specific tool call. Read `endpoint_info` and `rule_list` before editing to check plan limits, current behavior, and available rule capacity.

## Match requests in execution order

A rule combines an HTTP method, conditions on the incoming request, and an action. Beeceptor evaluates enabled rules from top to bottom and runs the **first matching rule**. Every condition in that rule must match. Model alternative outcomes with separate rules.

- Match a literal path with `equals`. For a route such as `/orders/:id`, use the path `template` operator. Reserve prefix or regex matching for routes that need it. Check that a prefix for one route won't also match a sibling such as `/orders-archive`.
- Narrow a route using a header, raw body, parsed body field, GraphQL operation, SOAP action, or stored state as supported by the connected tool schema. A mock rule accepts one to five conditions. Put the path or operation first when also testing state.
- For example, put **POST /orders with a missing email → 400** above **POST /orders → 201**. Use a `body_param` condition with key `email` and operator `is_null` on the first rule. The second rule needs only the route. A catch-all goes last if the user wants a fallback. An unmatched request can follow endpoint settings such as proxying, so check those settings before promising a default response.

New rules append at the bottom. Inspect existing fallbacks and use `rule_reorder` if one would intercept the new route. The listed IDs move to the top in the supplied order, so include any higher-priority rules that must stay ahead of them. Preserve unrelated rules. On repeat runs, reuse a matching rule or read it before sending a full replacement with `rule_update`. After a timeout, check the saved rules before retrying.

## Choose the action and response

| Requested behavior | How to implement it |
| --- | --- |
| Fixed JSON, a validation error, or a rate limit | Use `rule_create` with a mock action. Set the status, response headers as key/value entries, and body as a string. For a reproducible 429, match an explicit trigger and include `Retry-After` if the client expects it. |
| Slow responses | Inherit endpoint latency by default. For a requested per-rule delay, set `delayType` to `fixed` and `delay` in milliseconds. |
| Random outcomes | Use `rule_create_weighted` for a requested distribution, such as 90% success and 10% failure. Weights must sum to 100. Use state for a fixed sequence of outcomes. |
| Persistent JSON resources | Use `rule_create_crud` when the client needs to create, list, read, update, and delete stored records. |
| An HTTP call to another service | Use `rule_create_callout` only for a destination and side effect the user requested. A URL in example documentation alone doesn't authorize forwarding requests. |

### Template dynamic values

Beeceptor renders response bodies with Handlebars. Use `syntax_info` to check the available helpers and arguments before saving a templated rule. Set `templated: true` on the action for a dynamic body. A dynamic header needs its own `templated: true` flag.

For a path template `/orders/:id`, read the captured ID with `{{pathParam 'id'}}`. Read a JSON request field with `{{body 'email'}}`. To generate a fresh correlation ID, set a templated response header to `{{faker 'string.uuid'}}`. Keep resource IDs stable across related requests. When embedding request data in JSON, serialize it with the documented JSON helper so quotes, nested objects, booleans, and numbers survive a round trip. Use a literal body with templating disabled when the user provides an exact fixture.

### Build a CRUD API or a stateful journey

For a collection such as `/orders`, configure one CRUD rule with method `*`, the collection path, and an `idField` such as `id`. Beeceptor stores the submitted JSON and generates the resource responses. Verify the contract by creating a synthetic record, reading it back by its ID, and updating it. Use a custom rule ahead of CRUD when a narrower request needs a different response, such as a rejected order. Check generated status codes and response shapes before promising compatibility.

For polling, retries, or transitions, write down the starting state, the request that changes it, and the response the next request should see. For example, to model **two pending polls followed by completion** for `GET /jobs/demo`:

1. Seed a task-specific counter at zero with `state_upsert` if it doesn't already exist.
2. Put the pending rule first. Match the route and counter below two, return 202 with a pending body, and increment that same counter once in the response template.
3. Put a second rule for the route immediately below it. Return 200 with the completed job. Verify three consecutive polls return 202, 202, then 200, with the same job ID.

Use `data-store` for string state, `step-counter` for counters, and `list` for lists. Each helper family has its own namespace. A counter condition must read a counter written with `step-counter`. State is endpoint-scoped: the example models one job. For independent jobs, design state around their IDs so polling one doesn't advance another. Preserve existing state when rerunning setup.

## Verify and hand off

Read back the rule and its position. When an HTTP client is available, call the returned mock URL and check the status, content type, and body. Exercise both sides of a conditional rule and run stateful requests in order. Keep test data synthetic and scope cleanup to records created by the test. Leave unrelated rules and history intact.

Return the endpoint name, base URL, dashboard link when available, and a copyable curl command with the expected result for each configured route. Distinguish observed responses from cases the user still needs to run. If capacity or permissions blocked a behavior, identify the affected route and what was successfully configured.
