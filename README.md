# Nexus connector for AI assistants

Connect your AI assistant to **Nexus**, the freight brokerage TMS, and **iTracker** live tracking. Ask about your loads in plain language and let the assistant help with the routine work:

- **Find loads:** list loads by status, customer, carrier, lane, dates, open alerts or coverage, with a link to each one in Nexus.
- **Track a load:** find a load by number, reference, customer or lane, and get its live position, ETA and delays from iTracker.
- **Triage alerts:** see which loads need attention, grouped by severity, and acknowledge, snooze or resolve alerts.
- **Create a load:** turn order details or a pasted rate confirmation into a validated Nexus load.
- **Check a carrier:** look for signs of fraud, double brokering or cargo-theft risk on a carrier or a load, with the evidence and suggested next steps.
- **Quote:** request LTL quotes and compare carriers on price and transit time, then book the one you choose in Nexus. You can also check lane pricing and historical rates for truckload.

## Choose your assistant

| Assistant | Status | Who sets it up | Guide |
|---|---|---|---|
| Claude (web, desktop, Claude Code) | Pilot | You, or your Claude organization owner | [Claude](docs/claude.md) |
| ChatGPT (paid plans) | Pilot, read-only | You, or your ChatGPT workspace admin | [ChatGPT](docs/chatgpt.md) |
| Grok Bot | Planned | You, or your Grok team admin | [Grok](docs/grok.md) |
| Gemini Enterprise | Planned | Your Gemini Enterprise admin | [Gemini](docs/gemini.md) |

In Claude Code, install the plugin with:

```
/plugin install nexus-tms --marketplace tiltgroup/nexus-connector
```

Every assistant connects to the same Nexus connector, a remote MCP server at `https://nexus.tiltgroup.com/api/mcp`, and uses the same workflows from [`plugins/nexus-tms/skills/`](plugins/nexus-tms/skills).

## Before you start

- You need a Nexus user account.
- An administrator in your company with the **Manage Integrations** permission must turn on **Allow MCP connection** in Nexus under **Workspace settings → Connections → MCP**. Until then, the connector refuses requests.
- The assistant acts **as you**. Every request runs with your own Nexus permissions, so it can see and change only what you could in Nexus yourself. You sign in on the Nexus login page; the assistant never sees your password.
- iTracker data is read-only through the connector. In ChatGPT, Nexus is read-only too.
- The assistant describes every change and asks for your confirmation before it creates, updates, books or resolves anything.

To disconnect your assistant, remove the Nexus connector in its settings (in Claude: **Settings → Connectors**). An administrator can turn **Allow MCP connection** off at any time, which stops every assistant in your company from reaching Nexus.

## Example prompts

- "Where is load 48213 and will it make the delivery appointment?"
- "Which of my loads have critical alerts right now?"
- "Show me everything picking up in Texas tomorrow that still has no carrier."
- "Create a load for Acme Foods: pickup Dallas TX tomorrow 8am, deliver Atlanta GA Friday, 53' dry van, 38,000 lb of canned goods, customer rate $2,450."
- "Get LTL quotes for 4 pallets, class 70, 1,800 lb, from Chicago 60607 to Denver 80216, and tell me the cheapest one that arrives by Thursday."

## What's in this repository

| Path | What it is |
|---|---|
| `plugins/nexus-tms/` | The Claude plugin: its manifest, `.mcp.json` and the workflows in `skills/`, one `SKILL.md` per workflow and the single source for every assistant. The Claude directory reviews only this folder. |
| `.claude-plugin/marketplace.json` | The Claude plugin marketplace, pointing at `plugins/nexus-tms`. |
| `claude-plugin` branch | Built from `plugins/nexus-tms` on each release; the Claude directory submission tracks it. Don't edit it by hand. |
| `plugins/nexus-tms-chatgpt/` | The ChatGPT plugin. Its package takes the skills from `plugins/nexus-tms/skills`, leaving out create-load. |
| `plugins/nexus-tms-grok/` | The Grok plugin, under the MIT License. Its skills are read-only copies of the shared ones (see below). |
| `.cursor-plugin/marketplace.json` | The Grok plugin marketplace, pointing at `plugins/nexus-tms-grok`. |
| `grok-plugin` branch | Built from `plugins/nexus-tms-grok` on each `grok-v*` tag. Don't edit it by hand. |
| `scripts/`, `submission/` | Builds and checks the OpenAI directory submission (`submission/STATUS.txt`). |
| `docs/` | Setup guides per assistant. |
| `.github/workflows/release-grok.yml` | Publishes the `grok-plugin` branch on each `grok-v*` tag. Claude and ChatGPT are not touched. |
| `.github/workflows/release.yml` | Builds the downloads on each `v*` tag: the ChatGPT plugin package, the OpenAI submission archive, one zip per skill, and one instructions file for Gemini and Grok. |

Each [release](https://github.com/tiltgroup/nexus-connector/releases) has those downloads attached, so nobody has to build anything.

### Releasing

Claude and ChatGPT share a version and are released with a `v*` tag. A new version of either needs a new directory review, so Grok has its own version: raise it in `plugins/nexus-tms-grok/.cursor-plugin/plugin.json`, then tag `grok-v<version>`.

### Changing a shared skill

Grok reads its own copies of the skills, reworded for read-only use. After changing a skill in `plugins/nexus-tms/skills/` that Grok also has, carry the change over to `plugins/nexus-tms-grok/skills/` (`quote-and-book` is called `compare-quotes` there), then record that you did. The Grok release stops if this is skipped.

```bash
shasum -a 256 plugins/nexus-tms/skills/{assess-carrier-risk,find-loads,quote-and-book,track-load,triage-alerts}/SKILL.md > scripts/grok-skill-sources.sha256
```

## Privacy and support

- Privacy policy: https://tilt.ai/privacy-policy
- Support: https://tilt.ai/

Data you access through the connector stays subject to your company's agreement with Tilt Group. What you send to your AI assistant is handled under your agreement with its provider.

## License

Proprietary. Copyright (c) 2026 Tilt Group, all rights reserved; Tilt Group customers may use it with their AI assistants. See [LICENSE](LICENSE). The Grok plugin in `plugins/nexus-tms-grok/` is the exception: it is under the MIT License.
