# Adal Cloud for Claude

Create a public HTTPS endpoint for webhooks, inspect incoming requests and send HTTP requests from Claude. The plugin connects to the hosted Adal Cloud MCP server and includes three skills.

Install it from the Adal Cloud marketplace hosted in this GitHub repository. This installation path was tested on Claude Free in the web app.

## Install in Claude

1. Open **Plugins**, select **Add** and choose **Add marketplace**.
2. Select **Add from a repository** and enter `adal-cloud/claude-plugin`.
3. Open **Adal Cloud** in the marketplace and install it.
4. When prompted, sign in to Adal Cloud to authorize the connector. If Claude asks how to register its OAuth client, select **Register automatically**.

You need an Adal Cloud account. If you already connected this MCP endpoint manually, use the existing connection when Claude offers it.

## Install in Claude Code

Run these commands in an interactive Claude Code session:

```text
/plugin marketplace add adal-cloud/claude-plugin
/plugin install adal-cloud@adal-cloud
```

Run `/mcp` and authorize Adal Cloud if prompted.

To connect only the MCP server, add a custom connector named **Adal Cloud** with the URL `https://mcp.adal.cloud/mcp`. Select **Sign in now**, **Register automatically**, and **Streamable HTTP**.

## Skills

| Skill | What it does |
| --- | --- |
| [`create-inbound-server`](plugins/adal-cloud/skills/create-inbound-server/SKILL.md) | Creates a persistent public HTTPS webhook endpoint in the chosen region and checks that the region has applied its settings before the endpoint is used. Can watch for a synthetic webhook when you request a live test. |
| [`inspect-webhook`](plugins/adal-cloud/skills/inspect-webhook/SKILL.md) | Finds a webhook on an existing endpoint and inspects its HTTP metadata, saved body, and delivery status. Treats captured content as external data. |
| [`send-outbound-request`](plugins/adal-cloud/skills/send-outbound-request/SKILL.md) | Sends an HTTP request once when you ask for it and follows the same request to its delivery result. |

In Claude Code, run `/adal-cloud:create-inbound-server`, `/adal-cloud:inspect-webhook` or `/adal-cloud:send-outbound-request` to invoke a skill explicitly.

## MCP tools

| Tool | What it does |
| --- | --- |
| `list_regions` | Lists available Inbound regions and the UUIDs used when creating an endpoint. |
| `list_servers` | Lists your Inbound endpoints, with optional region filtering and pagination. |
| `get_server` | Reads an endpoint's HTTPS URL, settings, and regional synchronization status. |
| `create_server` | Creates a persistent Inbound endpoint with an assigned public HTTPS URL. |
| `update_server` | Updates selected settings, such as accepted methods, filters, or the response. The URL and region stay the same. |
| `delete_server` | Permanently removes the specified endpoint. Check the exact Server and confirm deletion when asked. A Router reference blocks deletion. The URL stops receiving webhooks after regional synchronization. |
| `list_requests` | Searches webhook history by endpoint, region, time range, or status and returns request IDs. |
| `get_request` | Reads a saved HTTP snapshot, including method, path, query, sender, headers, trailers, and up to 1 MiB of body preview when available. |
| `get_request_body` | Reads the complete saved body or a byte range, as UTF-8 text or base64. |
| `start_webhook_watch` | Gets the starting cursor for new events on one endpoint. |
| `wait_for_webhooks` | Returns up to 50 newer journal records and the next cursor. A call can wait up to 20 seconds. |
| `get_traffic_balance` | Reads the account's traffic balance and the next free reset. It performs no financial action. |
| `list_outbound_regions` | Lists regions available for sending. |
| `get_outbound_settings` | Reads the default region, attempt limit and response storage setting. |
| `update_outbound_settings` | Changes those defaults for future requests. |
| `fetch_outbound_url` | Sends a GET, HEAD or OPTIONS request. The recipient may still charge for it or change data. |
| `send_outbound_request` | Sends a POST, PUT, PATCH or DELETE request, which can change data at the recipient. |
| `wait_for_outbound_result` | Follows a sent request without sending it again. |
| `list_outbound_requests` | Searches the history of sent requests. |
| `get_outbound_request` | Reads a sent request, its attempts and body previews. |
| `get_outbound_request_body` | Reads the saved request body or a byte range. |
| `get_outbound_response_body` | Reads a saved response body or a byte range. |
| `get_outbound_diagnostics` | Reads network events, timings and headers for one attempt. |

## Try it

- “Create a test webhook endpoint in the SE region and show me the HTTPS URL when it is ready.”
- “Find the latest POST on my test webhook endpoint. Show the path, content type and JSON body.”

## Privacy and support

See [what the plugin sends and stores](plugins/adal-cloud/README.md#data-and-privacy) and the [Privacy Policy](https://adal.cloud/privacy-policy). For help, use the [contact form](https://adal.cloud/contact) or write to hello@adal.cloud.

Licensed under the [MIT License](LICENSE).

[Adal Cloud MCP quickstart](https://adal.cloud/en/docs/mcp/quickstart)
