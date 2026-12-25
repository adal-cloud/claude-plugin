# Adal Cloud

Receive webhooks, send HTTP requests and see what happened to each one without leaving Claude. The plugin connects Claude to your Adal Cloud account and adds three skills that guide the work.

## What you can do

- **Create an endpoint.** Pick a region, choose the accepted methods and get a permanent HTTPS URL once the region has applied the settings.
- **Watch for a test webhook.** Start watching, send a request and see it arrive.
- **Inspect a request.** Read the method, path, query, headers, body and delivery status, or find out why a request was rejected.
- **Send an HTTP request.** Send it from a chosen region, then check attempts, network details and the saved response.
- **Manage endpoints.** Change filters and responses, or delete an endpoint you no longer need.

## Before you start

You need an Adal Cloud account. When you first use the plugin, sign in to Adal Cloud and approve access. You can choose access for one hour or until revoked. Allow Outbound access if you want to send requests. Received webhooks, sent requests and saved responses use your account's traffic balance.

## Try it

- "Create a POST-only webhook endpoint in Sweden and show me the URL when it is ready."
- "Watch my test endpoint and tell me when the next webhook arrives."
- "Open the latest rejected request on my test endpoint and explain why it was rejected."
- "POST the text ping to my test endpoint once and show me the response."

## Skills

| Skill | What it does |
| --- | --- |
| `create-inbound-server` | Creates an endpoint in the chosen region and checks that it is ready. |
| `inspect-webhook` | Finds a received webhook and reads the parts needed to answer your question. |
| `send-outbound-request` | Sends a request once and follows it to its delivery result. |

## Data and privacy

The plugin contains no scripts or hooks. It connects to one remote MCP server, `https://mcp.adal.cloud/mcp`, operated by ADAL CLOUD LLP. Claude sends that server the arguments of each tool call, such as an endpoint ID, a date filter, endpoint settings, or the URL, headers and body of a request you ask it to send. Adal Cloud delivers that request to the URL you choose.

Tool results can include webhook headers, query parameters, sender IP addresses, bodies and saved responses. External parties control this content, and it may contain personal data or credentials. Adal Cloud keeps captured HTTP data for up to 90 days from receipt. To end access, revoke the connection in the Adal Cloud Dashboard under **Tokens** → **MCP** → **Manage MCP connections**.

[Privacy Policy](https://adal.cloud/privacy-policy) · [Terms of Service](https://adal.cloud/terms-of-service)

## Help

Read the [MCP quickstart](https://adal.cloud/en/docs/mcp/quickstart) and [Inbound through MCP](https://adal.cloud/en/docs/mcp/inbound). For support, use the [contact form](https://adal.cloud/contact) or write to hello@adal.cloud.
