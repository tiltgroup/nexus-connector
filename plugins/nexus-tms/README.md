# Nexus TMS for Claude

Work with **Nexus**, Tilt Group's freight brokerage TMS, and **iTracker** live tracking from Claude. The plugin connects Claude to the Nexus connector (`https://nexus.tiltgroup.com/api/mcp`) and adds step-by-step workflows:

- **Find loads** by status, customer, carrier, lane, dates, open alerts or coverage.
- **Track a load** and get its live position, ETA and delays from iTracker.
- **Triage alerts** grouped by severity, and acknowledge, snooze or resolve them.
- **Create a load** from order details or a pasted rate confirmation.
- **Check a carrier** for signs of fraud, double brokering or cargo-theft risk.
- **Compare LTL quotes** and check lane pricing; booking stays in Nexus.

## Setup

In Claude Code:

```
/plugin install nexus-tms --marketplace tiltgroup/nexus-connector
```

In Claude on the web or desktop, add the connector `https://nexus.tiltgroup.com/api/mcp` under **Settings → Connectors**, or ask your organization owner to add it for everyone.

- You need a Nexus user account. The first time Claude uses the connector, sign in with it on the Nexus login page; Claude never sees your password.
- An administrator in your company with the **Manage Integrations** permission must turn on **Allow MCP connection** in Nexus under **Workspace settings → Connections → MCP**.

## How it behaves

- Every request runs as you, with your own Nexus permissions.
- Claude describes every change and waits for your confirmation before it creates, updates or resolves anything.
- iTracker is read-only.

## Privacy and support

- Privacy policy: https://tilt.ai/privacy-policy
- Support: https://tilt.ai/
- Source and other assistants: https://github.com/tiltgroup/nexus-connector
