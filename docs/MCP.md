# HeyBrief as an Atlassian MCP server (bonus: Best app with Atlassian MCP)

HeyBrief is a Forge app that **exposes its own MCP server** with the `rovo:mcp` module. Claude, Cursor, VS Code or any MCP client gets the same eight tools as the HeyBrief voice page and the Rovo agent, behind the same yes gate, running as the signed-in user.

## Where to look

| Evidence | Where |
|---|---|
| The module | [`manifest.yml`](../manifest.yml), `rovo:mcp` key `heybrief-mcp` (8 tools) |
| The tool handlers | [`src/doors/rovo.ts`](../src/doors/rovo.ts): one thin adapter per tool over the shared engine |
| The yes gate every write goes through | [`src/engine/confirm.ts`](../src/engine/confirm.ts): single use, per user, 2-minute expiry, anything but yes cancels |
| Tests for the gate | [`test/confirm.test.ts`](../test/confirm.test.ts), [`test/hardening.test.ts`](../test/hardening.test.ts) |
| In the demo video | 2:22 of https://youtu.be/hnuLulebecs: Claude asks HeyBrief what is urgent, waits for "yes", and the incident changes in Jira |
| Server URL | `https://mcp.atlassian.com/forge/97ce7671-faa4-49b0-9eb4-30f946f590c9` |

## The eight tools

| Tool | Reads or proposes | What it does |
|---|---|---|
| `my-day` | reads, may propose one fix | The user's day in under 60 spoken words |
| `read-issue` | reads | One issue: summary, status, assignee, due date |
| `search-docs` | reads | Searches Confluence and reads the best match |
| `voice-standup` | proposes | Turns "I finished HB-6, HB-5 is blocked on legal" into a listed set of Jira changes |
| `risk-radar` | reads, proposes one fix | Top risks from six rules in code, each labelled confirmed or estimate |
| `explain-risk` | reads | "Why?": the rule that fired and the issues that prove it |
| `urgent-alerts` | proposes | Unowned P1, vendor outage on open work, blocker before a deadline; proposes one response plan |
| `confirm-change` | **writes** | Runs a proposal only when given its `confirmation_id` **and the user's own reply**; anything but yes cancels |

No tool writes directly. A proposing tool returns `proposed_changes` and a `confirmation_id`; the assistant must show the changes to the user and pass back their exact reply with `confirm-change`. The executor re-checks Jira permission before each write and leaves an audit comment naming the user. (Receipts with one-click Undo are shown for changes made on the voice page; Undo from the same receipt for MCP and Rovo changes is on the roadmap.)

## Connect a client (about 2 minutes)

1. A site admin turns on external access: **admin.atlassian.com > Apps > Sites > your site > Connected apps > HeyBrief**.
2. Add the server URL above to your MCP client and sign in with your Atlassian account.
3. Ask: *"Anything urgent in HB?"*, then answer *"yes"* or *"no"*.

## Verified live

On Jira Cloud through Claude (13–14 Nov 2026; `my-day` rechecked 11 Dec 2026): `my-day`, `read-issue`, `risk-radar`, `explain-risk`, `urgent-alerts` (in French too), and `voice-standup` + `confirm-change`, including a real write that ran only after "yes" and a cancel that changed nothing.
