---
name: agent-reach
description: >
  Route internet research, web search and URL reading to the current agent's
  built-in tools, external search, platform-specific channels, page extraction
  or host browser tools. Covers news, official sources, social posts, video
  transcripts and RSS. Fetch and verify content; not for posting or other
  write operations. Prefer a dedicated platform skill when one is available.
  Also use for Agent Reach installation, status, channel management and updates.
metadata:
  homepage: https://github.com/binawoh/Agent-Reach
  version: "{{VERSION}}"
---

# Agent Reach

One command for every platform: `agent-reach`. Read-only; prints one JSON object by default.

## Cost boundary

Use only capabilities verified to be free or included without additional charges.
An API key, balance or promotional credit does not prove this. **TinyFish is limited
to free Search / Fetch. Never invoke its Agent, Agent Batch, Browser or browser-session
creation through CLI, MCP, API or another skill.** Failed Fetch, promotional credits
or a generic request to use TinyFish do not authorize paid features. If cost is unknown
or the free allowance is exhausted, use another verified free channel or report the
gap. Do not top up, upgrade or consume paid balance automatically.

Discover the current skill location, session-provided search/read/browser tools,
loaded MCP tools, installed commands and their configuration at runtime. Discover
only what this task needs. A host named Codex or Claude does not prove that search
is available. Do not assume a username, drive, checkout path or agent.
The bundled PowerShell search script is optional; call available public MCP/CLI/API
interfaces directly or write an adapter while preserving task-based routing and keeping
credentials local. A missing fixed directory is not a reason to reinstall.
When Firecrawl CLI is needed, install it if missing and complete authentication if
unauthenticated. Verify authentication before searching;
follow [Firecrawl CLI setup](references/search.md#firecrawl-cli-准备). Do not skip
the backend just because its CLI has not been installed yet.

Use the host's search for current news, Exa for primary and technical sources, GitHub search for exact repository or code lookups, and Tavily, Firecrawl Search or free TinyFish Search when coverage is insufficient. For a known URL, try the host reader, Firecrawl or free TinyFish Fetch. Use the host browser for interactive pages and feedparser for RSS. Prefer an available dedicated platform skill for site actions. Honor an explicitly requested tool and identify any fallback. See [Search](references/search.md), [Reading and RSS](references/web.md) and [Personal updates](references/personal-maintenance.md).

## Choosing a route

The cost boundary applies to every route, including mounted MCP. Keep the task-based tool selection above; when the task calls for Agent Reach, choose between MCP and a local channel as follows.

1. **Check for Agent Reach MCP first**: before acting, inspect the current session's tool list for mounted `agent-reach` MCP tools (such as `search`, `read`, `creator_inspect`, `people_resolve`, `trend_scan`).
2. **MCP mounted, covers the target platform and satisfies the cost boundary → use MCP directly**: call the MCP tools right away. Do **not** announce "using the agent-reach skill", read `references/*.md`, or run local `agent-reach` / `opencli` shell commands.
3. **MCP not installed, target local channel / private session is outside MCP coverage, or MCP costs cannot be verified → use this local skill**: say "using the agent-reach skill (channel X)" first (once invoked, these rules apply for the whole session), then route as follows:
   - For public content, use your own search/read tools first (optionally `site:domain`). Check body text, comments and subtitles separately; when they are enough, answer directly without adding channels or logging in.
   - Use Reach when your tools are unavailable, the result lacks what the user needs, or the user wants a site action a channel declares. Unsure of actions and params? Run `agent-reach channels`.
   - An added channel (a default one, or one added with `add`) sends search/read straight to its site tool. For channels not added yet, search/read first try anonymous public web access; results mark it with `backend: public-web`. `--backend public-web` limits to public web; `--backend <backend>` picks a site tool.
   - A platform name or link only identifies the source; it never triggers install or login by itself.
   - Snippets, page shells, comment counts and subtitle track lists are not body text, comments or subtitles; say which you have. If the user skips login, still deliver the public results already gathered.

```bash
agent-reach channels                      # actions and params per channel
agent-reach <channel> <action> [args]     # e.g. agent-reach bilibili search "rust async" --limit 5
agent-reach read <url>                    # picks the channel from the URL
```

## Results and errors

- `ok: true` → content in `items`; each has `title / url / author / published_at / text`, upstream data in `raw`.
- `ok: false` → branch on `error.code` and follow `error.hint`:

| error.code | What to do |
|---|---|
| `NEED_SETUP` | Missing dependency or key. Run `agent-reach add <channel>` as hinted; for a key, the user provides it, then `agent-reach configure <key>` |
| `NEED_LOGIN` | Keep existing results and tell the user login is needed; `agent-reach login <channel>` opens the browser and the user logs in themselves. Never log in for them or ask for a password |
| `UPSTREAM_BROKEN` | This platform is temporarily not working; `message` is what was reported. Tell the user which platform is unavailable and roughly why, by platform name, without naming tools; run `agent-reach update` once, after they agree, only if the message points to an outdated tool; never retry in a loop |
| `TIMEOUT` | Check the failed stage and channel status (`agent-reach doctor --text`); do not retry or reopen windows in a loop |
| `RATE_LIMITED` | The platform rate-limited; Reach paused the channel. Wait `retry_after_seconds`; do not switch backends |
| `PLATFORM_BLOCKED` | The platform wants verification (captcha/risk check). Stop; the user resolves it on the official page. Do not switch accounts or backends |
| `BUSY` | The browser stayed full for the 2-minute wait in line, or the user has a login window open. Retry later, or after the user says they are logged in; do not close the window or switch profiles |
| `NOT_FOUND` | Content does not exist; check the link or ID |
| `BAD_INPUT` | Wrong arguments; run `agent-reach channels` for usage |

On `PLATFORM_BLOCKED`, `RATE_LIMITED`, `NEED_LOGIN` or `BUSY`, stop this attempt; do not retry with other accounts, backends or browsers. A network failure or a failure on one machine does not mean "the platform requires login".

## Login and the dedicated browser

All browser channels share one dedicated browser (CloakBrowser preferred, falling back to installed Chrome). It runs headless by default, closes after 10 idle minutes and reopens on the next call. Calls may run in parallel, including from subagents: up to 2 per platform and 4 in total run at once, the rest wait in line, and two searches on the same platform start at least 10 seconds apart.

The first time a site is used, if the user's Chrome is connected to the OpenCLI extension, that site's login is copied once into the dedicated browser and reused afterwards; only that site is copied and the source browser is untouched. Only when the login has expired or there is no source to copy from does the user run `agent-reach login <channel>` and log in themselves. Refreshing, choosing a source and logging out are in [Sessions](references/sessions.md): read it when the user wants to log in, log out or switch accounts, or on `NEED_LOGIN`.

## Platform notes

- Xiaohongshu read returns text descriptions only; never claim to understand the images or video.
- When a Boss Zhipin search result has `salary_encoded=true`, never guess the salary digits; read the job link for the readable salary in the detail.
- What each platform offers publicly and what Reach adds is in [Capability scope](references/capabilities.md): read it when the user asks "what can it get / is it complete" or you need to judge completeness.

## Channels

{{CHANNEL_TABLE}}

`default` channels are installed by default and can be removed; updates never add a removed one back. The `login` column is the authentication entry point, not a prerequisite for public content.

## After installation

After `agent-reach setup`, show `result.installation_report.markdown` to the user as is: no additions, removals, reordering, extra greeting or tables. The program generates it.

## When the user wants to manage Agent Reach

| User says | You run |
|---|---|
| Add a platform | `agent-reach add <channel>`; dependencies install automatically. Tell the user only what they must do (log in or provide a key) |
| Remove a platform | `agent-reach remove <channel>` |
| Log in / login expired | `agent-reach login <channel>`; the user logs in themselves in the window that opens |
| Log out | `agent-reach logout <channel>` |
| Status / what works | `agent-reach doctor --text`; for a live test `agent-reach check <channel> --text` |
| Upgrade / update | `agent-reach update` |
| Uninstall | show `agent-reach uninstall --dry-run` first, then `agent-reach uninstall` once they confirm |
| Another AI should use it | `agent-reach skill link <that AI's skills folder>`; `agent-reach skill` shows where it is placed now |
| An AI should not get it user-wide (e.g. registered per project) | `agent-reach skill unlink <that AI's skills folder>`; setup and update no longer put it back |

Troubleshooting, browser maintenance and uninstall details are in [Maintenance](references/maintenance.md): read it when an update fails, the browser will not start, or the user wants to uninstall.

## When there is a new version

Any result with `meta.update` means a newer version exists. Mention it once per conversation, in the user's language and plain words:

1. Agent Reach has a new version (`meta.update.latest`).
2. What changed: 1 to 3 short points from `meta.update.notes`.
3. Ask whether to update; run `agent-reach update` only after the user agrees.

## Red lines

- Read only. Never post, comment, like or message.
- Never log in for the user; never ask for or print passwords, cookies or other credentials.
- Ordinary queries never change dependencies or update automatically.
