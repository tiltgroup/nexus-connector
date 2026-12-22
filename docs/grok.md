# Nexus in Grok

> **Planned.** Sign-in from Grok Bot is still being tested. This page describes how setup will work.

These steps are for **Grok Bot**. You add Nexus as a custom connector in the desktop app. There is no Nexus plugin in the Grok marketplace yet.

## Add the connector

1. In the Grok Bot desktop app, open **Connect apps** and select **Add a custom connector**.
2. Enter:
   - Name: `Nexus TMS`
   - Type: **Remote HTTPS**
   - Server URL: `https://nexus.tiltgroup.com/api/mcp`
   - OAuth Client ID: `ai-grok`
   - Client secret: leave empty. Nexus doesn't use one for Grok.
3. Select **Add plugin** and sign in with your Nexus account. Finish within about 10 minutes, or Grok Bot makes you start again.

If the connector shows **Disabled by team admin**, ask your Grok team admin to allow it.

## Add the workflows (optional)

Grok Bot can save instructions as a skill. Download `nexus-instructions.md` from the latest [release](https://github.com/tiltgroup/nexus-connector/releases) and ask Grok Bot to save its contents as a skill. The file is shared by every assistant, so it also describes changes such as creating loads, which Grok can't make.

## Using it

Ask about your loads in a chat. Grok gets read-only access: it can look things up in Nexus and iTracker but not change anything. Make changes in Nexus itself.

The broker you sign in with must have **Allow MCP connection** turned on in Nexus, under **Workspace settings → Connections → MCP**.
