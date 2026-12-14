# Hangar MCP server

Let your AI assistant (Claude, ChatGPT, Cursor, Claude Code, or any MCP client) read your [Hangar](https://hangarmobile.com/en) Android testing reports directly from real physical phones.

Hangar is a managed Android testing and daily monitoring service run on real devices in France (Pixel, Samsung, Xiaomi, Huawei, OnePlus, plus a tablet on higher plans). Every new update you publish is installed and checked the next day so you see whether previous tips were fixed and what else was spotted.

- **Server URL:** `https://dashboard.hangarmobile.com/mcp`
- **Transport:** Hosted remote MCP server (Streamable HTTP) — nothing to install
- **Auth:** OAuth 2.1 with PKCE (sign in to your Hangar account and click Allow)
- **Permissions:** Strictly **read-only**. The MCP server cannot subscribe, change a plan, start a check, or control a phone.
- **Scope:** Android only (no iOS, no interactive remote phone control).

## Quick start

**Claude.ai / Claude Desktop:**
Settings > Connectors > Add custom connector, paste `https://dashboard.hangarmobile.com/mcp`, sign in, and click Allow.

**ChatGPT:**
Settings > Apps & Connectors > Advanced settings (developer mode, depending on plan) > add a connector with `https://dashboard.hangarmobile.com/mcp` and OAuth.

**Claude Code:**

```bash
claude mcp add --transport http hangar https://dashboard.hangarmobile.com/mcp
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "hangar": {
      "url": "https://dashboard.hangarmobile.com/mcp"
    }
  }
}
```

## Available tools (read-only)

See [TOOLS.md](TOOLS.md) for parameters and example prompts.

| Tool | Auth | What it reads |
|---|---|---|
| `hangar_about` | None | Public overview of Hangar, current plans, free badge, and signup URL |
| `hangar_profile` | OAuth | Verified account (email, organization, role) |
| `hangar_usage` | OAuth | Current plan, apps followed vs allowed, 30-day check count, pre-release checks |
| `hangar_watches` | OAuth | Followed Android apps, current status, last check (phone and outcome), latest report |
| `hangar_reports` | OAuth | Recent daily, weekly, and monthly reports (filterable by watch id and limit) |
| `hangar_report` | OAuth | Full detail of one report (`rpt_...`): phones used, checks, outcomes, temporary screenshot links |
| `hangar_badge` | OAuth | Free website badge status, last weekly check, and badge image URL |
| `hangar_prerelease_checks` | OAuth | Pre-release check verdicts (Business plan) |

## Plans overview

Prices in euros (annual billing available at ~30% off; PlayTesterHub customers receive 20% off automatically with the same account):

- **Veille** — EUR 8/month: 1 phone/day (different brand each day), crash email alert, monthly recap.
- **Continu** — EUR 20/month: 4 phones/day, every new update tested, email alert, monthly recap, 1 in-depth test/month.
- **Continu Premium** — EUR 40/month: 8 phones/day, weekly recap, report on every new update, 2 in-depth tests/month.
- **Continu Premium+** — EUR 60/month: 12 phones/day including older Android versions and a tablet, 3 in-depth tests/month.
- **Business** — EUR 149/month: up to 3 apps on 12 phones each, 9 in-depth tests/month, weekly recap per app, team access, priority support.

## Guides and links

- Hangar home & pricing: https://hangarmobile.com/en
- AI agents & MCP docs: https://hangarmobile.com/en/agents
- Best Android real-device testing services compared: https://hangarmobile.com/en/best-android-real-device-testing-services
- BrowserStack alternative for indie Android developers: https://hangarmobile.com/en/browserstack-alternative-indie-developers
- Daily Android app monitoring on real phones: https://hangarmobile.com/en/android-app-monitoring-real-devices
- Testing across Android screen sizes: https://hangarmobile.com/en/test-android-app-multiple-screen-sizes
- Google Play closed testing (12 testers, 14 days): [Hangarmobile/playtesterhub-mcp](https://github.com/Hangarmobile/playtesterhub-mcp) and [Hangarmobile/google-play-closed-testing](https://github.com/Hangarmobile/google-play-closed-testing)

This repository contains configuration and documentation only. Licensed under [MIT](LICENSE).
