# Security

**Supported versions:** the hosted Jumon MCP server, which is always the latest release: `https://mcp.jumonintelligence.com/mcp`.

## How access works

Sign in with a Jumon account when the AI client asks. That connection uses OAuth. ChatGPT, Cursor, and other clients use the server URL `https://mcp.jumonintelligence.com/mcp`. Claude users add Jumon from the Claude directory and then sign in.

Ad accounts are connected separately, in the Jumon app, through each platform's official OAuth and official API: LinkedIn Ads, Google Ads, Reddit Ads, Meta Ads, Microsoft Advertising, and Google Analytics 4. Jumon stores encrypted tokens and refreshes them. Jumon never sees or stores platform passwords. Assistants never hold provider secrets.

## Approval

A person approves every write before it goes live. Write tools wait for that approval in Always Ask mode, and a successful write is recorded in the change log. Scheduled automations are read-only. They can send briefs and alerts. They never change live ads.

Meta Ads writes wait for approval like every other platform. Google Analytics access is read-only.

## Data

What is accessed, and how it is stored, is set out in the [Privacy Policy](https://jumonintelligence.com/privacy) and the [Data Processing Agreement](https://jumonintelligence.com/dpa).

As those pages state:

- Jumon receives OAuth tokens and the scopes granted on the platform consent screen, plus a limited identity snapshot (such as an email, username, or provider subject id) so the dashboard can show which account is connected.
- OAuth tokens and stored API response payloads are encrypted at rest with AES-256-GCM. Data in transit between the customer, Jumon, and the database uses TLS.
- Operational logs record tool calls: user and organization identifiers, provider, tool name, status, duration, and sanitized arguments. Successful writes are kept in a change log (for example, before and after values for a budget or status).
- Encrypted copies of advertising API and MCP response bodies are kept for customer service history, audit, and support. The Privacy Policy retains those payloads for up to six months by default, and for no longer than one year for LinkedIn advertising account administration and reporting data. LinkedIn lead form responses and offline conversion event payloads are not stored.
- Jumon processes this personal data to provide the service. It is not used for Jumon's own advertising or to train general-purpose AI models.

## Revoking access

Disconnect a platform in the Jumon dashboard, or revoke Jumon's app in that platform's account permissions. Disconnecting deletes that connection's OAuth tokens and identity snapshot. Encrypted response payloads for that connection are deleted after a 30-day grace period if the platform is not reconnected. Other retention periods are in the Privacy Policy.

Deleting the Jumon account is by email to juan@jumonintelligence.com, until a control exists in the product, as the Data Processing Agreement describes.

## Reporting a vulnerability

Report a vulnerability by email to juan@jumonintelligence.com. That is the contact on the [support page](https://jumonintelligence.com/support) and in the Privacy Policy. The same address is where to write if an account may be compromised; disconnect the affected platforms as well.
