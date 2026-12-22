# Nexus TMS for Grok

Ask Grok about your loads in **Nexus**, Tilt Group's freight brokerage TMS, and **iTracker**, its live driver-tracking app.

- **Find loads** by status, customer, carrier, lane, dates or open alerts.
- **Track a load:** its live position, ETA and delays.
- **Triage alerts:** which loads need attention, by severity.
- **Check a carrier** for signs of fraud, double brokering or cargo-theft risk.
- **Compare quotes:** LTL quotes already requested in Nexus, lane pricing and historical rates.

The plugin only reads. Make changes in Nexus itself.

## Before you start

- You need a Nexus user account. Nexus is a service for Tilt Group's customers.
- An administrator in your company with the **Manage Integrations** permission must turn on **Allow MCP connection** in Nexus, under **Workspace settings → Connections → MCP**.

There is nothing to configure. The first time Grok uses the plugin, sign in on the Nexus login page. Grok never sees your password, and every request runs with your own Nexus permissions.

## What it connects to

| Address | Why |
|---|---|
| `https://nexus.tiltgroup.com/api/mcp` | The Nexus MCP server, which also reads iTracker |
| `https://sso.tiltgroup.com` | Sign-in (OAuth with PKCE). The client ID `ai-grok` is public, and there is no secret |

The plugin contains no scripts, hooks or commands.

## Example prompts

- "Which of my loads have critical alerts right now?"
- "Show me loads picking up tomorrow that still have no carrier."
- "Where is my most recent load, and will it make its delivery appointment?"

## License

MIT, for this plugin only. See [LICENSE](LICENSE). Using Nexus itself needs an account and is covered by your company's agreement with Tilt Group.
