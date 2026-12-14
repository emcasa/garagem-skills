---
name: garagem-connect
description: Set up or troubleshoot the Garagem plugin when its tools are missing, OAuth needs authorization, the workspace is wrong, or a request fails before a tool executes.
---

# Connect Garagem

The server is https://app.garagem.ai/api/mcp?catalog=claude using Streamable HTTP and OAuth 2.1 with dynamic client registration and PKCE. The full /api/mcp path and catalog=claude query parameter are required for this plugin. Never ask the person to paste passwords, API keys, access tokens, refresh tokens, session cookies or authorization codes into chat.

1. Install/open this plugin and use its supported Connect/Authorize flow. Let the person sign in on Garagem and choose the intended workspace in the consent screen. Do not submit consent on their behalf.
2. Confirm the account and workspace shown by Garagem before the person accepts. Authorization binds this connection to that workspace; switching the browser workspace later does not change the connection's binding.
3. Start a new Claude conversation, enable Garagem in the conversation's plugins menu, and request one read-only action, for example "Mostre até cinco imóveis do meu catálogo". Report the actual result or exact error. Do not claim the connection is verified until a tool has succeeded.

## Diagnose by the failing step

| Symptom                                   | Next action                                                                                                                                                                           |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Garagem is installed but tools are absent | Open the connection, refresh metadata, start a new chat and explicitly select Garagem. If still absent, capture the exact host error.                                                 |
| OAuth sign-in or consent fails            | Check the supported sign-in flow and the workspace shown; do not weaken MFA, copy credentials or repeatedly reconnect blindly.                                                        |
| Tool returns 401 or invalid_token         | Use the normal reconnect/authorize flow. Do not inspect or reuse another person's stored token.                                                                                       |
| Tool returns 403 / permission denied      | Report the rejected action. A Garagem workspace administrator can review the member's role, MCP enablement and allowed profiles. Connection success alone does not grant data access. |
| Analytics entitlement unavailable         | Explain that the report requires the account's marketing_analytics capability or other returned entitlement; keep available report sections and do not bypass the gate.               |
| Successful result is empty                | Explain that the search returned no matching accessible records. Check requested filters before treating it as a permission failure.                                                  |
| Rate limit                                | Respect retryAfterSeconds. Do not interpret a rate limit as invalid credentials.                                                                                                      |
| Wrong workspace                           | Reauthorize through the normal flow with the intended workspace; do not send arbitrary tenant headers.                                                                                |

For support, capture the exact prompt, local time with timezone, visible error and failing tool name if available. Do not include tokens or customer record payloads. Public contact information is at https://www.garagem.ai/.
