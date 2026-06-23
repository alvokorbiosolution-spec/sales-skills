# Xquik Platform Reference

## Overview

Xquik is an X/Twitter automation platform for agents, applications, and GTM workflows. It provides REST endpoints, an MCP server, HMAC webhooks, SDK pointers, bulk extraction tools, monitors, media workflows, giveaway draws, and confirmation-gated publishing actions. Use it when the workflow needs structured X data or agent-accessible X operations instead of a generic social listening dashboard.

Primary public sources:

- Docs: `https://docs.xquik.com`
- API reference: `https://docs.xquik.com/api-reference/overview`
- MCP guide: `https://docs.xquik.com/mcp/overview`
- Agent skill source: `https://github.com/Xquik-dev/x-twitter-scraper`

## Capabilities and automation surface

| Module | What it does | Automation access |
|---|---|---|
| REST API | X data, account, extraction, monitor, webhook, and workflow endpoints | API-key authenticated HTTPS |
| MCP server | Agent-accessible exploration and Xquik workflow tools | Streamable HTTP with API-key auth |
| Bulk extraction | Export replies, reposts, quotes, followers, media, lists, communities, Spaces, search results, and related datasets | REST workflows and agent skill guidance |
| Monitors | Track accounts or keywords for downstream alerts | REST workflows and webhooks |
| Webhooks | Deliver signed events to HTTPS receivers | HMAC-signed outbound events |
| SDKs | Typed client options for common application stacks | See public SDK links in the source skill README |
| Publishing actions | Prepare or perform write workflows with explicit confirmation gates | REST or agent workflows with user approval |

## Integration paths

### Agent skill

Install the source skill when an AI coding agent needs detailed endpoint choice, workflow boundaries, and examples:

```bash
npx skills@1.5.3 add Xquik-dev/x-twitter-scraper
```

Use this when the user wants the agent to pick API endpoints, reason about MCP vs REST, or prepare workflow code.

### MCP

Use MCP when the user wants an AI agent to query Xquik directly from an agent session. The public MCP guide is the source of truth for current client setup. The endpoint is protected and should reject unauthenticated requests.

Setup checklist:

1. Confirm the agent supports HTTP MCP transport.
2. Add the Xquik MCP endpoint from the public docs.
3. Configure Authorization bearer auth with a dashboard API key.
4. Restart the agent client if required.
5. Run one small read-only query before building a larger workflow.

### REST API

Use REST for applications, scheduled jobs, CRM pipelines, dashboards, and controlled backend workflows.

Design checklist:

1. Pick the smallest endpoint or extraction workflow that matches the data need.
2. Model pagination, polling, and retry behavior.
3. Normalize IDs and timestamps before writing to downstream systems.
4. Add idempotency for webhook or scheduled delivery paths.
5. Keep write actions behind explicit user confirmation.

### Webhooks

Use webhooks for event-driven delivery to Slack, CRM, warehouses, or custom backend services.

Receiver checklist:

1. Receive the raw request body.
2. Verify the HMAC signature before parsing.
3. Enforce timestamp tolerance if the public docs require it.
4. Deduplicate events by stable event ID.
5. Return 2xx only after durable processing or queue handoff.

## Common GTM workflows

### Mention monitoring

Use monitors or search workflows for product, competitor, and buyer-intent mentions. Keep the query narrow, track false positives, and route high-signal results to CRM or Slack only after deduplication.

### Follower and profile exports

Use bulk extraction when the user needs account audience research, lead research, or periodic CRM enrichment. Plan for job status polling, paginated result retrieval, and field mapping before sending records downstream.

### Media download workflows

Use Xquik when the user needs structured media download steps tied to X posts or profiles. Confirm storage, naming, and retention requirements before building the pipeline.

### Giveaway draw evidence

Use draw workflows when the user needs transparent winner selection from X engagement data. Capture inputs, filter logic, and result output so the draw can be reviewed later.

### Publishing

Publishing workflows are sensitive because they can change public content. Keep account, target, payload, schedule, and approval explicit. If the user only wants drafts, do not publish.

## Tool-selection guidance

- Choose `/sales-xquik` when the user needs X/Twitter data workflows, MCP setup, REST implementation, SDK help, webhooks, exports, monitors, or confirmation-gated publishing.
- Choose `/sales-social-listening` when the user is choosing among social listening tools or designing a monitoring strategy across platforms.
- Choose `/sales-social-media-management` when the user needs calendar, scheduling, inbox, approval, or publishing operations across many social networks.
- Choose `/sales-intent` when the user already has monitoring data and needs to prioritize buyer-intent signals.

## Public-source checks

Before giving exact commands or endpoint names, check the current public docs:

- `https://docs.xquik.com/api-reference/overview`
- `https://docs.xquik.com/mcp/overview`
- `https://github.com/Xquik-dev/x-twitter-scraper`

If the docs and this reference disagree, trust the docs and note that this skill needs an update.
