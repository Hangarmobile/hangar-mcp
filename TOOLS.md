# Hangar MCP tools reference

All tools exposed by `https://dashboard.hangarmobile.com/mcp` are **read-only**. Only `hangar_about` works without authentication; every other tool requires OAuth 2.1 (PKCE) with your Hangar account.

## Tools

### `hangar_about`
- **Auth:** none
- **Parameters:** none
- **Returns:** service description, public links, current plans (Veille, Continu, Continu Premium, Continu Premium+, Business), free badge info, and dashboard URL.

### `hangar_profile`
- **Auth:** OAuth (`read`)
- **Parameters:** none
- **Returns:** verified user id, email, organization name, and role. Never accepts a model-supplied user id or email.

### `hangar_usage`
- **Auth:** OAuth (`read`)
- **Parameters:** none
- **Returns:** active plan, number of apps followed vs plan allowance, checks executed over the last 30 days, and pre-release checks used this month.

### `hangar_watches`
- **Auth:** OAuth (`read`)
- **Parameters:** none
- **Returns:** list of followed Android apps (`wch_...`), current health state, last check details (phone brand/model, outcome), and latest report summary.

### `hangar_reports`
- **Auth:** OAuth (`read`)
- **Parameters:**
  - `watch` (optional string, `wch_...`): limit results to one followed app.
  - `limit` (optional integer, `1` to `20`): maximum number of reports to return.
- **Returns:** recent daily, weekly, and monthly reports with status and readable text.

### `hangar_report`
- **Auth:** OAuth (`read`)
- **Parameters:**
  - `id` (required string, `rpt_...`): report identifier from `hangar_reports`.
- **Returns:** full report including every device tested, individual check outcomes, and temporary signed links to screenshots.

### `hangar_badge`
- **Auth:** OAuth (`read`)
- **Parameters:** none
- **Returns:** status of the free Hangar website badge registered for your organization, last weekly check, and badge image URL.

### `hangar_prerelease_checks`
- **Auth:** OAuth (`read`)
- **Parameters:** none
- **Returns:** list of pre-release checks (Business plan) with GO / GO with warnings / NO-GO verdicts.

## Example prompts for your AI assistant

- "Check `hangar_watches` and tell me if any of my Android apps broke or slowed down today."
- "Fetch the latest Hangar report for my app, inspect the failed check and summarize what broke on Xiaomi or Samsung."
- "Compare this week's Hangar reports against last week's after our v1.4.2 release."
- "Check `hangar_usage` and tell me how many in-depth or pre-release checks we have left this month."
